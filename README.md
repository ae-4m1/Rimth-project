# Rimth Project — مشروع رِمْث 🌱

**Combating desertification and afforesting the UAE desert with self-evolving neural networks**
**مكافحة التصحّر والتشجير في الصحراء الإماراتية باستخدام شبكات عصبية تتطوّر ذاتيًا**

- 🌐 Landing page / الصفحة التعريفية: [kfntest.com/rimth](https://kfntest.com/rimth/)

**Languages:** [English](#english) · [العربية](#العربية)

---

<a id="english"></a>

# English

## Why "Rimth"?

Rimth (*Haloxylon salicornicum*) is a native desert shrub. It is one of the first plants to bind moving sand. The project follows the same logic: **stabilize the dunes first, then plant trees.** A tree planted on a moving dune gets buried or uprooted. A tree planted on stabilized sand survives and gives shade and cooling.

## The problem

- **Sand encroachment:** in Liwa (Al Dhafra, Abu Dhabi), wind carries sand toward roughly **156°**. The sand buries farms, roads and young seedlings.
- **Scarce, salty groundwater:** the freshwater lens under the dunes is limited, and it gets saltier toward the sabkha flats.
- **Extreme heat:** temperatures can pass 48 °C, with sandstorms and droughts.
- **Costly conventional planting:** irrigation on a fixed schedule uses a lot of water, and few seedlings survive.

## The solution: a digital twin of the desert, run by a brain that learns

We built a **live digital copy** of the Liwa desert from real data:
- **Terrain:** the SRTM 30 m elevation model, including the dunes and the sabkha.
- **Climate:** real daily and hourly ERA5 weather from 1980 to today. We use it to compute how much sand the wind can move.
- **36 real sites** (50×50 m) in interdune corridors, on slopes and crests, in sabkha and at farm edges.
- **Six native species:** Ghaf, Samar, Rimth, Thumam, Arta and the date palm.

Inside this twin, a **brain made of neural networks** runs the afforestation day by day. Over thousands of generations of evolution it learns the best plan.

---

## How the neural networks work in the desert

### 1) The manager brain: a network that builds itself (NEAT)

Nobody designed the main brain by hand, and its structure is not fixed. It starts as a **population of about 70 networks** with no hidden neurons, and then evolves:
- **Mutations** add new connections, and add new neurons when the problem needs deeper reasoning.
- **Speciation** protects different "schools of thought" so one of them can't wipe out the others too early.
- **Survival of the fittest:** the networks that produce the best plan survive and reproduce.

**Senses (40 inputs)** include:
- The site type and its position on the dune.
- Soil moisture and salinity, and groundwater depth.
- Heat and wind forecasts.
- How stabilized the dune is, and the risk of sand drift.
- The traits of each species.
- Emergency flags.
- Stress signals sent by the plants themselves.

**Decisions (6 outputs)**:
1. Should we plant now?
2. Which species fits this site?
3. How much surface irrigation?
4. How much deep irrigation?
5. Salt leaching.
6. Installing palm-frond sand fences.

### 2) The reward: stabilization before afforestation

The network learns what we reward it for, and the reward has two phases:
- **Phase 1 (the base): dune stabilization.**
  - The network is rewarded for reducing sand drift and for stabilizing moving dunes.
  - The tools are rows of palm-frond fences and pioneer shrubs (Rimth, Thumam, Arta).
  - The rows are laid **perpendicular to the wind** (66°↔246°).
  - A stabilized site shelters the sites downwind of it, up to 2.5 km away.
- **Phase 2: afforestation.**
  - The shade and cooling from Ghaf and Samar only count in full on a stabilized dune.
  - Planting them on moving sand is **penalized**.

**Red lines**, enforced from the first generation:
- Plant survival of at least 60%.
- Plant health of at least 70%.
- No bankruptcy.
- No species above 25% of the plants, and at least 4 species.

Every brain is tested on **several different real 5-year weather windows**. The **harshest drought window** (2001–2005) is held out: training never sees it. This shows the brain understood the weather instead of memorizing it.

### 3) Plant intelligence: every plant has a small brain

Each species has **its own small neural network** (9 inputs → 5 hidden → 3 outputs). It runs every day at every site and decides:
- **Opening or closing its stomata:** saving water vs. growing.
- **Where to put its energy:** deeper roots or more shoots and leaves.
- **A distress signal** to neighbouring plants, the way mycorrhizal fungal networks do in nature.

The plant brains evolve **side by side** with the manager brain. The manager "hears" the plants' distress signals and learns to respond with irrigation, salt leaching or fences.

### 4) The Research Brain: it reads science and expands itself

A **second, independent brain** works in the background:
- **It finds the current bottleneck:** thirst, salinity, plants buried by sand, or sand drift.
- **It searches scientific papers for solutions** (OpenAlex, Semantic Scholar, arXiv), including in other fields:
  - Aerodynamics: windbreaks with optimal porosity.
  - Soil microbiology: cyanobacterial biocrust.
  - Materials: hydrogel and biochar.
  - Dew harvesting.
- **It extracts measured values** from paper abstracts, then reduces them with a lab-to-field transfer factor.
- **It turns them into a safe physics module.** The module's formula is checked mathematically in an isolated sandbox. Any formula that is unrealistic or unreasonably expensive is rejected.
- **It injects new neurons into the live manager brain:** a new sense and a new decision. They start with weights close to zero, so the current brain behaves exactly as before.
- **It tests them for 25 generations,** including a test on the hidden drought window.
  - If the plan improves, the module is **adopted**.
  - If the plan gets worse, or the brain never uses the new decision, it **rolls back automatically** to the previous version. The idea goes on a "tabu list" so it is never tried again.

### 5) Structural evolution: breaking plateaus

If there is no improvement for more than 50 generations:
- The chances of adding new neurons and connections **go up**, to as much as ×2.
- **New neurons get an 18-generation protection period.** During it they can't be deleted, they don't count toward the size penalty, and their weights are tuned more strongly. This gives them a fair chance before selection judges them.

---

## From the brain to the field

The **decision dashboard** turns the winning brain's decisions into plain language for decision makers and farmers:
- **Impact indicators:**
  - Share of dunes stabilized.
  - Reduction in sand drift.
  - Water saved per 1% of dunes stabilized.
  - Plant survival.
  - Cost in AED.
- **This week's field action plan:**
  - Where to install palm-frond fence rows, with coordinates.
  - Where to plant pioneer shrubs, and when Ghaf and Samar are allowed.
  - The nightly irrigation and salt-leaching schedule for each site.
- **Visual proof:**
  - An eye-level 3D view of the site.
  - A before/after preview.
  - A printable official report.

### Current simulation results

Compared with irrigation on a fixed schedule (the conventional method):

| Indicator | Brain's plan | Conventional |
|---|---|---|
| Dunes stabilized | ~20% | ~4% |
| Sand drift reduction | ~23% | ~7% |
| Water per 1% of dunes stabilized | ~77% less | — |
| Plant survival | ~99% | — |

> **An honest note:** these are **simulation** results. The plant, soil, groundwater and sand-movement physics are simplified models with estimated coefficients. The digital twin is a tool for comparing strategies and choosing the best one; it is not a field guarantee. The plan also uses **more water per surviving plant** than the conventional method, because it plants trees and not only shrubs. That is why we measure the saving per 1% of dunes stabilized.

---

## Data sources

- **Elevation:** SRTM 30 m (OpenTopoData).
- **Weather:** ERA5 via Open-Meteo.
- **Roads and farms:** © OpenStreetMap contributors.
- **Satellite imagery:** Esri World Imagery.
- **Scientific papers:** OpenAlex, Semantic Scholar and arXiv.

---

<a id="العربية"></a>

# العربية

## لماذا «رِمْث»؟

الرِّمْث (*Haloxylon salicornicum*) شجيرة صحراوية محلية من أوائل النباتات التي تثبّت الرمال المتحركة. والمشروع يعمل بالمنطق نفسه: **نثبّت الكثبان أولًا، ثم نزرع الأشجار**. فالشجرة التي تُزرع على كثيب متحرك تُدفن أو تُقتلع، أما الشجرة التي تُزرع على رمل ثابت فتعيش وتُظلّ وتبرّد.

## المشكلة

- **زحف الرمال:** في منطقة ليوا (الظفرة، أبوظبي) تنقل الرياح الرمل باتجاه يقارب **156°**. يدفن الرمل المزارع والطرق والشتلات.
- **ندرة المياه الجوفية وملوحتها:** عدسة المياه العذبة تحت الكثبان محدودة، وتزداد ملوحتها في السبخات.
- **حرارة قاسية:** قد تتجاوز الحرارة 48° مئوية، مع عواصف رملية وموجات جفاف.
- **التشجير التقليدي مكلف:** الري بجدول ثابت يستهلك ماءً كثيرًا، ونسبة الشتلات التي تنجو منخفضة.

## الحل: توأم رقمي للصحراء يديره «دماغ» يتعلّم

بنينا **نسخة رقمية حيّة** من صحراء ليوا على بيانات حقيقية:
- **التضاريس:** نموذج ارتفاعات SRTM بدقة 30 متر، فيه تضاريس الكثبان والسبخات.
- **المناخ:** طقس حقيقي يومي وساعي من ERA5، من 1980 حتى اليوم، ومنه نحسب قدرة الرياح على نقل الرمل.
- **36 موقعًا حقيقيًا** (50×50 متر) في الممرات بين الكثبان، وعلى المنحدرات والقمم، وفي السبخات، وعلى أطراف المزارع.
- **ستة أنواع نباتية محلية:** الغاف، السمر، الرِّمْث، الثُّمام، الأرطى، نخيل التمر.

داخل هذا التوأم يدير **دماغٌ من الشبكات العصبية** التشجيرَ يومًا بيوم، ويتعلّم عبر آلاف الأجيال من التطوّر أفضل خطة.

---

## كيف تعمل الشبكات العصبية في الصحراء؟

### 1) دماغ المدير — شبكة تبني نفسها بنفسها (NEAT)

الدماغ الرئيسي ليس شبكة ثابتة صمّمها إنسان. يبدأ بـ**مجتمع من نحو 70 شبكة** بلا أي خلايا مخفية، ثم يتطوّر:
- **الطفرات:** تضيف وصلات جديدة، وتضيف خلايا عصبية جديدة عندما تحتاج المشكلة تفكيرًا أعمق.
- **الأنواع (Speciation):** تحمي «مدارس التفكير» المختلفة من أن تقضي عليها مبكرًا مدرسةٌ واحدة.
- **البقاء للأصلح:** تبقى الشبكات التي تنتج أفضل خطة، وتتكاثر.

**الحواس (40 مدخلًا)**، ومنها:
- نوع الموقع وموقعه على الكثيب.
- رطوبة التربة وملوحتها، وعمق المياه الجوفية.
- توقعات الحر والرياح.
- مدى تثبيت الكثيب وخطر زحف الرمل.
- صفات كل نوع نباتي.
- حالات الطوارئ.
- إشارات الإجهاد التي ترسلها النباتات نفسها.

**القرارات (6 مخرجات)**:
1. هل نزرع الآن؟
2. أي نوع نباتي يناسب هذا الموقع؟
3. كمية الري السطحي.
4. كمية الري العميق.
5. غسيل الأملاح.
6. تركيب مصدّات سعف النخيل.

### 2) نظام المكافأة — التثبيت قبل التشجير

تتعلّم الشبكة بحسب ما «نكافئها» عليه، والمكافأة على مرحلتين:
- **المرحلة الأولى (الأساس): تثبيت الكثبان.**
  - تُكافأ الشبكة على خفض زحف الرمل وعلى تثبيت الكثبان المتحركة.
  - الوسائل: صفوف مصدّات سعف النخيل وشجيرات رائدة (رِمْث، ثُمام، أرطى).
  - تُزرع الصفوف **متعامدة على اتجاه الريح** (66°↔246°).
  - الموقع المثبَّت يحمي ما خلفه بالاتجاه المعاكس للريح حتى مسافة 2.5 كم.
- **المرحلة الثانية: التشجير.**
  - لا تُحسب فائدة الغاف والسمر (الظل والتبريد) كاملةً إلا على كثيب ثابت.
  - زراعتها على رمل متحرك **تُعاقَب** عليها الشبكة.

**الخطوط الحمراء**، وتُفرض من الجيل الأول:
- نجاة النباتات لا تقل عن 60%.
- صحتها لا تقل عن 70%.
- لا إفلاس.
- لا يتجاوز أي نوع 25% من النباتات، مع 4 أنواع على الأقل.

يُختبر كل دماغ على **فترات طقس حقيقية مختلفة** مدة كل منها 5 سنوات. وتُترك جانبًا **أقسى فترة جفاف لم يرها التدريب أبدًا** (2001–2005)، حتى نتأكد أن الدماغ لم «يحفظ» الطقس بل فهمه.

### 3) ذكاء النبات — لكل نبتة دماغ صغير

لكل نوع نباتي **شبكة عصبية صغيرة خاصة به** (9 مدخلات ← 5 مخفية ← 3 مخرجات). تعمل كل يوم في كل موقع، وتقرّر:
- **فتح الثغور أو إغلاقها:** توفير الماء مقابل النمو.
- **توزيع الطاقة:** بين تعميق الجذور ونمو الأغصان والأوراق.
- **إشارة استغاثة** تنتقل إلى النباتات المجاورة، كما تفعل شبكات الفطريات الجذرية في الطبيعة.

تتطوّر أدمغة النباتات **جنبًا إلى جنب** مع دماغ المدير. والمدير «يسمع» استغاثات النباتات ويتعلّم أن يستجيب لها بالري أو غسيل الأملاح أو المصدّات.

### 4) الدماغ الباحث — يقرأ العلم ويوسّع نفسه

يعمل **دماغ ثانٍ مستقل** في الخلفية:
- **يحدّد عنق الزجاجة الحالي:** العطش أو الملوحة أو دفن الرمل للنباتات أو زحف الرمل.
- **يبحث عن حلول في الأوراق العلمية** (OpenAlex وSemantic Scholar وarXiv)، وفي مجالات أخرى أيضًا:
  - الديناميكا الهوائية: مصدّات بمسامية مثالية.
  - علم الأحياء الدقيقة: القشرة الحيوية من البكتيريا الزرقاء.
  - المواد: الهيدروجل والفحم الحيوي.
  - حصاد الندى.
- **يستخرج الأرقام المقاسة** من ملخصات الأوراق، ثم يخفّضها بمعامل تحويل من ظروف المختبر إلى الحقل.
- **يحوّلها إلى وحدة فيزيائية آمنة.** تُفحص صيغتها رياضيًا في بيئة معزولة (Sandbox)، وتُرفض أي صيغة غير واقعية أو مكلفة بشكل غير منطقي.
- **يحقن خلايا عصبية جديدة في دماغ المدير وهو يعمل:** حاسّة جديدة وقرار جديد يبدآن بوزن قريب من الصفر، فلا يتغيّر سلوك الدماغ الحالي.
- **يختبرها 25 جيلًا،** مع اختبار على فترة الجفاف المخفية.
  - إن تحسّنت الخطة، **تُعتمد**.
  - إن ساءت أو لم يستخدم الدماغ القرار الجديد، **يتراجع تلقائيًا** إلى النسخة السابقة، ويُسجَّل الحل في «القائمة المحظورة» حتى لا يُجرَّب مرة أخرى.

### 5) التطوّر الهيكلي — كسر الركود

إذا توقّف التحسّن أكثر من 50 جيلًا:
- **تتضاعف** احتمالات إضافة خلايا ووصلات جديدة، حتى ×2.
- **تحصل الخلايا الجديدة على مهلة حماية مدتها 18 جيلًا.** خلالها لا تُحذف، ولا تُحتسب عليها عقوبة الحجم، وتُضبط أوزانها بقوة أكبر حتى تأخذ فرصتها قبل أن يحكم عليها الانتقاء.

---

## من الدماغ إلى الميدان

تترجم **لوحة القرار** قرارات الدماغ الفائز إلى لغة واضحة لمتخذ القرار والمزارع:
- **مؤشرات الأثر:**
  - نسبة الكثبان المثبتة.
  - خفض زحف الرمل.
  - المياه الموفّرة لكل 1% من الكثبان المثبتة.
  - نسبة نجاة النباتات.
  - التكلفة بالدرهم.
- **خطة العمل الميدانية لهذا الأسبوع:**
  - أين تُركّب صفوف سعف النخيل، مع الإحداثيات.
  - أين تُزرع الشجيرات الرائدة، ومتى يُسمح بالغاف والسمر.
  - جدول الري الليلي وغسيل الأملاح لكل موقع.
- **إثبات بصري:**
  - منظر ثلاثي الأبعاد للموقع على مستوى العين.
  - معاينة «قبل/بعد».
  - تقرير رسمي قابل للطباعة.

### نتائج المحاكاة الحالية

مقارنةً بالري بجدول ثابت (الطريقة التقليدية):

| المؤشر | خطة الدماغ | الطريقة التقليدية |
|---|---|---|
| الكثبان المثبتة | ~20% | ~4% |
| خفض زحف الرمل | ~23% | ~7% |
| المياه لكل 1% كثبان مثبتة | أقل بنحو 77% | — |
| نجاة النباتات | ~99% | — |

> **ملاحظة صادقة:** هذه نتائج **داخل المحاكاة**. فيزياء النبات والتربة والمياه الجوفية وحركة الرمل فيها نماذج مبسّطة ومعاملات تقديرية. التوأم الرقمي أداة لمقارنة الاستراتيجيات واختيار الأفضل، وليس ضمانًا ميدانيًا. كما أن الخطة تستهلك **ماءً أكثر لكل نبتة ناجية** من الطريقة التقليدية، لأنها تزرع أشجارًا لا شجيرات فقط. لذلك نقيس التوفير لكل 1% من الكثبان المثبتة.

---

## مصادر البيانات

- **الارتفاعات:** SRTM 30 م (OpenTopoData).
- **الطقس:** ERA5 عبر Open-Meteo.
- **الطرق والمزارع:** © OpenStreetMap contributors.
- **الصور الفضائية:** Esri World Imagery.
- **الأوراق العلمية:** OpenAlex وSemantic Scholar وarXiv.
