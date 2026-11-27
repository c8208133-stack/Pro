# ট্রান্সক্রিপ্ট নামানোর নির্দেশনা (আপনার নিজের পিসিতে)

1. yt-dlp ইনস্টল করুন: `pip install -U yt-dlp` (বা https://github.com/yt-dlp/yt-dlp/releases থেকে exe)।
2. `ids.txt` নিয়ে একটা খালি ফোল্ডারে রাখুন, সেখানে টার্মিনাল খুলুন।
3. চালান:

   yt-dlp --skip-download --write-info-json --write-auto-subs --write-subs --sub-langs "en.*" --sub-format vtt --sleep-requests 1 --ignore-errors -o "%(id)s" -a ids.txt

4. যে `.vtt` ও `.info.json` ফাইল তৈরি হবে সেগুলো zip করে চ্যাটে আপলোড করুন।

ছোট করে শুরু করতে: ids.txt-এর প্রথম ১০ লাইন রেখে বাকি মুছুন (ফাইলটা ভিউ অনুযায়ী বেশি থেকে কম সাজানো)।
বট-চেক এলে: `--cookies-from-browser chrome` যোগ করুন (আপনার নিজের ব্রাউজার, আপনার নিজের পিসিতে)।
