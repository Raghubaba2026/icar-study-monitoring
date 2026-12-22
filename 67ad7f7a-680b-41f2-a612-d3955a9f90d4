# ICAR Study Monitoring App — Setup Guide (Hindi)

यह एक installable PWA starter app है। इसमें मौजूदा 20 Chapters और 409 topic checklist items शामिल हैं। सभी विद्यार्थियों का progress Supabase Cloud Database में सेव होगा। **यह package अभी आपके live database/hosting से जुड़ा नहीं है**; नीचे के setup के बाद live होगा।

## 1) Supabase project बनाइए
1. https://supabase.com पर अपना account बनाकर नया project बनाएं।
2. Project बनने के बाद **Project Settings → API** खोलें।
3. वहां से **Project URL** और **anon / publishable public key** कॉपी करें। `service_role` key कभी कॉपी न करें।
4. Supabase में **Authentication → Providers → Email** खोलें और **Confirm email** बंद करें, क्योंकि इस app में विद्यार्थी email के बजाय Login ID इस्तेमाल करते हैं।
5. `schema.sql` की पूरी सामग्री Supabase **SQL Editor** में paste करके Run करें।

## 2) App को Database से जोड़ें
1. `config.js` खोलें।
2. `SUPABASE_URL` में Project URL paste करें।
3. `SUPABASE_ANON_KEY` में anon/public key paste करें।
4. Save करें।

> `service_role` key, database password या admin password कभी `config.js` में न डालें।

## 3) अपना Admin account बनाएं
1. App को hosting पर publish करने के बाद खोलें।
2. **New Registration** चुनें और अपना नाम, अपना Login ID तथा कम-से-कम 6 अक्षरों/अंकों का password डालकर account बनाएं।
3. Supabase → SQL Editor में यह command चलाएं (अपना Login ID भरें):

```sql
update public.profiles
set role = 'admin'
where username = 'YOUR_ADMIN_LOGIN_ID';
```

4. App में logout करके फिर login करें। अब Admin Dashboard खुलेगा। Admin account का password केवल आपको पता होना चाहिए। Admin बनाने के बाद किसी दूसरे account को admin role न दें।

## 4) विद्यार्थी कैसे जुड़ेंगे?
- विद्यार्थी उसी hosted app URL को खोलेंगे।
- **New Registration** में अपना नाम, Login ID और 6+ character password बनाएंगे।
- अगली बार उसी Login ID और password से login करेंगे।
- एक Login ID केवल एक बार register हो सकती है।
- उनका progress cloud में सेव होगा और दूसरे mobile/browser पर login करने पर वापस आएगा।

## 5) Hosting और Installable App
PWA install के लिए app को HTTPS hosting पर रखना जरूरी है। आप GitHub Pages, Netlify या Vercel जैसे static hosting पर इस folder की files publish कर सकते हैं। Hosting के बाद URL को mobile Chrome में खोलें और browser menu से **Install app / Add to Home screen** चुनें।

## 6) Admin features
- कुल registered students
- Average progress
- प्रत्येक विद्यार्थी का overall progress
- Login ID और नाम से search
- विद्यार्थी की पूरी Chapter-wise / Topic-wise checklist

## Important security notes
- Admin privilege केवल Supabase database में role `admin` देकर मिलता है। Frontend में कोई hardcoded admin password नहीं है।
- Supabase RLS policies विद्यार्थी को केवल अपना progress बदलने देती हैं; Admin सभी progress पढ़ सकता है।
- Student password Supabase Auth संभालता है; app password को database में plain text में नहीं रखता।
- यह username आधारित login है। App username को internal email-shaped identifier में बदलता है; असली email address की जरूरत नहीं है।
- `config.js` में केवल anon/public key डालें। Service role key कभी browser में न डालें।
- विद्यार्थी को अपना Login ID और Password सुरक्षित रखना होगा। Password भूलने पर अभी self-service recovery flow شامل नहीं है; Admin को account reset करने के लिए Supabase Auth dashboard में मदद करनी होगी।

## Test before sharing
1. पहले अपना admin account बनाकर admin role दें।
2. एक test student account बनाएं और कुछ topics tick करें।
3. Admin Dashboard में student की progress verify करें।
4. दूसरे browser/device से उसी student account में login करके verify करें कि ticks sync हो रहे हैं।
5. फिर app URL विद्यार्थियों के साथ share करें।
