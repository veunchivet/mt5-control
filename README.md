# Chivet-kh MT5 Control

App HTML សម្រាប់គ្រប់គ្រងគណនី MT5 ពីទូរស័ព្ទ តាមរយៈ MetaApi Cloud។

## មុខងារ
- មើល Balance, Equity, Floating P/L, Free Margin, Margin Level (live)
- តម្លៃ Bid/Ask/Spread live សម្រាប់ XAUUSD និង symbol ផ្សេងៗ
- BUY / SELL Market ជាមួយ SL/TP ៥ របៀប៖ Price, Δ Price, Points, Pips, ប្រាក់ ($)
- បិទ Position, បិទពាក់កណ្តាល, កែ SL/TP, SL = Break-even
- បិទទាំងអស់ / បិទតែចំណេញ / បិទតែខាត
- Cancel Pending Orders
- ប្រវត្តិ Trade (ថ្ងៃនេះ / 7 ថ្ងៃ / 30 ថ្ងៃ) + Win rate

## 🤖 Bot (Buy Stop / Sell Stop)
- **START** → ដាក់ Buy Stop ខាងលើ + Sell Stop ខាងក្រោម ឆ្ងាយ **Digit** points
- ម្ខាងចូល → Pending ម្ខាងទៀត**ដេញតាមតម្លៃ** ឆ្ងាយ **Gap** points (រំកិលរាល់ **Step** points)
- ចំណេញដល់ **BE** → SL ទៅ BE + **Lock** → រត់តាមតម្លៃ ឆ្ងាយ **Trail** points
- Position បិទអស់ → លុប Pending នៅសល់ → វគ្គថ្មី (**Loop**)
- **STOP** → ឈប់ + លុប Pending របស់ Bot (Positions នៅដដែល)
- Bot ប៉ះតែ Order magic `20261203` ប៉ុណ្ណោះ
- ⚠️ Bot ដំណើរការតែពេល App បើក & អេក្រង់ភ្លឺ (**SL Server** = backup ពេលបិទទូរស័ព្ទ)

## ១. រៀបចំ MetaApi
1. ចុះឈ្មោះនៅ https://app.metaapi.cloud
2. **Accounts → Add account** → MT5 login, password, server (ឧ. `Exness-MT5Trial`)
3. Copy **Account ID**
4. **API access** → Generate token → Copy token

## ២. ដាក់លើ GitHub Pages
1. បង្កើត repo ថ្មី (ឧ. `mt5-control`)
2. Upload `index.html` (និង README.md)
3. **Settings → Pages → Source: Deploy from a branch → main / root → Save**
4. រង់ចាំ ១-២ នាទី → បើក `https://<username>.github.io/mt5-control/`

## ៣. ប្រើលើទូរស័ព្ទ
1. បើក link ក្នុង Chrome → ⋮ → **Add to Home screen** (ដូច App)
2. ចូល ⚙️ Settings → ដាក់ Token + Account ID → ចុច **🔌 ភ្ជាប់**
3. លើកដំបូងអាចចំណាយ ១-៣ នាទី (MetaApi កំពុង deploy)

## ⚠️ សុវត្ថិភាព
- **កុំ**សរសេរ Token ចូលក្នុង `index.html` មុន push ឡើង GitHub — repo សាធារណៈ អ្នកណាក៏មើលឃើញ
- Token រក្សាទុកតែក្នុង browser នៃទូរស័ព្ទអ្នក (localStorage)
- បើចង់ឱ្យអ្នកផ្សេងប្រើ App នេះ ម្នាក់ៗត្រូវប្រើ Token/Account ផ្ទាល់ខ្លួន
- សាកលើ **Demo account** មុនជានិច្ច
- ប្រើ investor password បើចង់មើលតែប៉ុណ្ណោះ

## Symbol suffix
Broker ខ្លះប្រើ `XAUUSDm`, `XAUUSD.r` ។ល។ — ចូល Settings → ស្វែងរក "XAU" → ចុចបន្ថែម។

## ថ្លៃ MetaApi
MetaApi មាន free tier ប៉ុន្តែគិតតាមម៉ោងដែលគណនី deploy។ បើក **Undeploy ពេលផ្តាច់** នៅ Settings ដើម្បីសន្សំ។

## 📦 ធ្វើជា APK (Android) ដែលមាន Package name
App នេះជា PWA រួចហើយ (មាន `manifest.webmanifest`, `sw.js`, icons) ដូច្នេះអាចបំលែងជា APK បាន៖
1. បើក https://www.pwabuilder.com → ដាក់ link GitHub Pages របស់ App → **Start**
2. ចុច **Package for stores → Android**
3. **Package ID**: ឧ. `com.chivetkh.mt5` (អក្សរតូច, គ្មាន space, ត្រូវតែមិនជាន់គេ)
4. App name: `Chivet MT5` → **Download** → បាន `.apk` (ដំឡើងផ្ទាល់) និង `.aab` (សម្រាប់ Play Store)
5. **រក្សាទុក signing key** ដែល PWABuilder ផ្តល់ឱ្យ — ត្រូវប្រើពេល update App

**ចង់បិទ URL bar ក្នុង App (full screen)?** Android ត្រូវការ `assetlinks.json` នៅ root domain៖
`https://veunchivet.github.io/.well-known/assetlinks.json` → ត្រូវដាក់ក្នុង repo ឈ្មោះ `veunchivet.github.io`
(PWABuilder ផ្តល់ file នេះឱ្យក្នុង zip)។ បើគ្មាន App នៅតែដំណើរការ តែឃើញ URL bar តូចខាងលើ។
