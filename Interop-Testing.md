# TEAP Interop Testing

For logs, in the table below, the links correspond to:

 * Supplicant (Client): 
    * for Windows 10 and 11 this is the [ETL capture file](https://gist.github.com/jimdigriz/327ef6afa808a1b291d12d68857dec05)
 * Authentication Server:
    * for FreeRADIUS this is effectively the output captured from `-X`
 * Result:
    * packet capture of the RADIUS traffic from the Authenticator to the Authentication Server
    * RADIUS client secret is `testing123`

## `.pcapng`

To decode the [`.pcapng` (includes the TLS key log)](https://wiki.wireshark.org/TLS#embedding-decryption-secrets-in-a-pcapng-file) correctly with wireshark, it is recommend you use version 4.1.x or 4.2.x as:
 * later than v4.3.0rc1 requires a [hack applied](#wireshark-hack)
 * earlier than (though not inclusive of) version 4.3.0rc1 works
    * `6b95c52` prevents dissection (though the TLS layer is decrypted) of the inner methods (also affects EAP-TTLS, PEAP, ...)
 * version 4.1.0 or later is required to decoding TEAP for you
 * version 3.7.0 or later if you only require the TLS layer is decrypted and are happy to decode by TEAP by hand

## Results

| Supplicant (Client) | Authenticator | Authentication Server | (Inner) Methods | Result | Notes |
|-                    |-              |-                      |-                |-       |-      |
| Windows 11 (24H2 x64) | hostapd (`25876e9`) | FreeRADIUS (3.2.x:`93a87d4`) | `eap-mschapv2[user]` | Success | Supplicant only uses MSK |
| Windows 10 (22H2 x64) | hostapd (`25876e9`) | FreeRADIUS (3.2.x:`93a87d4`) | `eap-mschapv2[user]` | Success | Supplicant only uses MSK |

## Wireshark Patch
```
From ae0430ce7f01bb2735cbce163b58b70decd9be59 Mon Sep 17 00:00:00 2001
From: Alexander Clouter <alex@coremem.com>
Date: Sun, 16 Feb 2025 18:14:38 +0000
Subject: [PATCH 1/1] hack to fix dissector not being called since
 6b95c52a49a3b0640838a56cdca009194569bd8e

---
 epan/dissectors/packet-tls.c | 13 ++-----------
 1 file changed, 2 insertions(+), 11 deletions(-)

diff --git a/epan/dissectors/packet-tls.c b/epan/dissectors/packet-tls.c
index ccffb503c4..e9bcd59285 100644
--- a/epan/dissectors/packet-tls.c
+++ b/epan/dissectors/packet-tls.c
@@ -708,16 +708,7 @@ dissect_ssl(tvbuff_t *tvb, packet_info *pinfo, proto_tree *tree, void *data _U_)
      *       the conv_version, must set the copy in the conversation
      *       in addition to conv_version
      */
-    /* Get the conversation with the deinterlacing strategy,
-     * assuming it does exist, as created by an underlying proto.
-     */
-    conversation = find_conversation_strat(pinfo, conversation_pt_to_conversation_type(pinfo->ptype), 0);
-    if(conversation == NULL) {
-        conversation = conversation_new(pinfo->num, &pinfo->src,
-            &pinfo->dst, conversation_pt_to_conversation_type(pinfo->ptype),
-            pinfo->srcport, pinfo->destport, 0);
-    }
-
+    conversation = find_or_create_conversation(pinfo);
 
     ssl_session_save = ssl_session = ssl_get_session(conversation, tls_handle);
     session = &ssl_session->session;
@@ -4345,7 +4336,7 @@ tls13_exporter(packet_info *pinfo, bool is_early,
     }
 
     /* Lookup EXPORTER_SECRET based on client_random from conversation */
-    conversation_t *conv = find_conversation_strat(pinfo, conversation_pt_to_conversation_type(pinfo->ptype), 0);
+    conversation_t *conv = find_conversation_pinfo(pinfo, 0);
     if (!conv) {
         return false;
     }
-- 
2.39.5
```