# Privacy Policy / गोपनीयता नीति — Yantra-Kavach (यन्त्र-कवच)

*© 2026 Srishti Construction (Kshiteesh Singh)*

## English
- Yantra-Kavach does **not** collect, sell or send any private data (SMS, contacts, photos, calls, location, passwords). We run **no server**.
- App checks, alerts, history and settings stay only on your phone. The per-app network log lives only in memory and is erased when the app closes.
- The local VPN is used **only to inspect DNS queries** so ad/tracker/scam addresses can be blocked. Other traffic does not pass through it. DNS queries go encrypted (DoT/DoH) to Quad9 (9.9.9.9) or Cloudflare (1.1.1.1).
- The only network requests: blocklist update (GitHub, weekly), new-version and payment-link notice (GitHub public files `version.json` and `paylink.json`; sideload build only, can be disabled in Settings), licence-revocation list (GitHub `revoked.txt`; if GitHub is unreachable, the same public files are read from the jsDelivr CDN as a fallback — read-only, no identifier sent), and — only when you run it — the password check (k-anonymity: only the first 5 characters of the SHA-1 hash are sent to haveibeenpwned.com). None of these requests carries any identifier of you.
- The domain names your apps look up (DNS) are sent, encrypted, to the resolver Quad9 or Cloudflare to get an answer; they are subject to those providers' own privacy policies. We never see them.
- Usage Access is used only to show which app consumes battery/data. Notification, VPN and other permissions are used only for the visible feature they enable.
- Battery history, charging habits, thermal and stress data stay only on your phone. In the Google Play version there is no new-version check and no payment-link fetch (Play handles both), and the weekly list is a malware/phishing list downloaded from malware-filter.gitlab.io (URLhaus data); the Play version does not block ads.
- Trial: only the trial start date (a tiny file) is included in Android Auto Backup so reinstalling does not restart the trial. Nothing else is backed up. In the Google Play version, purchases and subscriptions are processed by Google Play; we receive only the entitlement status from Google Play on your device, never your payment details. New installs get a 7-day free trial; the subscription renews automatically every 3 months until you cancel in Play Store → Subscriptions.
- Family mode (optional, both builds): SafeSearch is enforced on the phone by answering google/youtube/bing names with those companies' own published "safe" addresses; nothing is sent to us.
- Family mode list: when you turn it on, the adult-site list (StevenBlack porn-only hosts, from GitHub) is downloaded once and refreshed weekly; the optional PIN is stored only on your phone as a hash. Daily app limits use Usage Access and are evaluated on the phone.
- Your own list subscriptions: the https addresses you add are fetched (and refreshed weekly) only from that address; nothing about you is sent.
- "Stop DoH bypass" (optional, off by default) only changes which DNS names are answered on your phone; it sends nothing anywhere.
- Category blocking (optional, sideload build only): when you turn a category on, its list (StevenBlack hosts, from GitHub) is downloaded once and refreshed weekly; nothing about you is sent.
- "Share log" and "Wrongly blocked? Report" work only when you tap them: you choose the app that receives the list of recent domains, or your browser opens a pre-filled public GitHub issue containing only that domain name. Nothing is sent automatically.
- Optional permissions (each requested only when you open the feature that needs it): Modify system settings (brightness/timeout tips), Phone state (4G/5G signal tips), Usage Access (battery/data per app), All-apps list (permission and tracker audit). Declining any of them only disables that feature.
- Backups you create contain only your preferences and exemption lists, saved to your Downloads folder by you.
- "Delete all data" in Settings (or uninstalling) removes everything.
- Contact: use the support link in the app's Play Store listing. Children: the app is not directed at children under 13.
- Detection is heuristic: it shows suspicions, not guarantees.

## हिंदी
- यन्त्र-कवच आपका कोई निजी डेटा (SMS, संपर्क, फ़ोटो, कॉल, लोकेशन, पासवर्ड) इकट्ठा, बेचता या भेजता नहीं। हमारा कोई सर्वर नहीं है।
- जाँच, अलर्ट, इतिहास और सेटिंग्स सिर्फ़ आपके फ़ोन में रहती हैं। ऐप-वार नेटवर्क लॉग सिर्फ़ मेमोरी में रहता है।
- VPN सिर्फ़ DNS सवाल जाँचने के लिए है; बाकी ट्रैफ़िक इससे नहीं गुज़रता। DNS सवाल एन्क्रिप्टेड रूप में Quad9 या Cloudflare पर जाते हैं।
- इंटरनेट-अनुरोध सिर्फ़: ब्लॉक-सूची अपडेट (GitHub), नए संस्करण की जाँच (बंद की जा सकती है), और आपके चलाने पर पासवर्ड-जाँच (SHA-1 के सिर्फ़ 5 अक्षर)।
- सेटिंग्स में "सारा डेटा मिटाएँ" या ऐप हटाने से सब मिट जाता है।
