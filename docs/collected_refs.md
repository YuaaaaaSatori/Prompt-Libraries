# 资料索引(一般向)

阿燐整理的提示词资料:对公开教程、文章、仓库、实测的摘要、短提示词短语与来源链接。**许可不明或限制性许可的来源只保留摘要与链接,不转载原文。**

共 1313 条。按「大类 → 子分类」排列;每条给出主题、来源链接、来源许可标注。摘要、提示词全文见 `data/general/collected_refs.jsonl.gz`。


## 1 场景主题(100 条)


### 1.1 室内与居所场景(17)

- **#212 室内场所细分与“无人背景图”写法** — [rin87 場所/風景のプロンプト集](https://rin87.com/sd-location-prompt/) · 教程/文章 · 许可标注:未标注
- **#349 让“风”看得见：飘落物、窗帘、效果线** — [で、AIはなんて？ 風の表現のプロンプト集](https://ai-nante.com/ai-wind-prompt-guide/) · 教程/文章 · 许可标注:未标注
- **#592 Backrooms、Poolrooms 与 Dreamcore 的区分：阈限空间靠“写实”让人不安；Dreamcore 是模仿梦境的超现实拼贴** — [FlashBoards: Liminal Space（Backrooms 与 Dreamcore 段）](https://flashboards.yaroflasher.com/learn/film-movements/liminal-space/) · 实测 · 许可标注:未标注
- **#854 视频会议虚拟背景：按坐着的眼平机位拍、中间三分之一保持安静（头会挡住、抠像在发际肩线最不准）、两侧放书架植物窗户、光的方向和颜色跟自己房间一致、浅景深、1920×1080 无文字** — [Promptkoi](https://promptkoi.com/blog/ai-virtual-background-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2、2.3
- **#864 背景提示的顺序与排错：地点只写一个、再加一个时间或光；“只画背景”要写 scenery, no people 并在负面放 person/1girl/face/hands；室内出天空就负面 outdoors, sky 并把 indoors 放在地点前；白底出家具就把 simple background, white background 前移；人物变小就写明 full body/upper body 并去掉 wide shot** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/background-prompt-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3、2.1
- **#951 年代主题人像场景清单（imageat 60s–90s 四篇）：60s mod（graphic mod studio、color-block paper backdrop、go-go boots、pop-art repetition、direct-flash party、contact-sheet casting）/ 70s（wood-paneled room、golden-hour road trip、disco floor、record-listening living room、sunken lounge、roller rink）/ 80s（power suit、new-wave color-block、aerobics editorial、mall studio、arcade night、Miami pastel、night drive）/ 90s（minimal supermodel studio、grunge bedroom、slip dress in hotel hallway、rave wide-angle、disposable-camera night out、windbreaker）** — [imageat Blog](https://imageat.com/blog/70s-photoshoot-ideas-outfits-poses-props) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5、4.1
- **#989 室内空间提示公式：[风格][房间]，[3–4 种真实材质与色彩]，[2–3 件锚点家具]，[光与时间]，[机位]，interior photography --ar 3:2 --raw；只写 modern living room 永远是同一张米色沙发；风格速查：Japandi（浅橡木、亚麻、纸、暖灰+炭色点缀，低矮家具、留白、瓶中一枝）/ Scandinavian / Mid-century modern（胡桃柚木、芥末橄榄焦橙、锥形腿）/ Industrial（裸砖混凝土黑钢皮革、黑钢框玻璃）/ Wabi-sabi（limewash、生灰泥、石、本色亚麻、手作陶器）** — [Dreamdrive Learn](https://www.dreamdrive.ai/learn/midjourney/midjourney-interior-design-prompts/) · 教程/文章 · 许可标注:未标注
- **#1047 纯场景图（无人物）的写法：scenery, indoors/outdoors, no humans 打底，负面放 1girl, 1boy, person, face, portrait；cafe、bedroom、street 这类词本身会招来人物，要和 no humans 成对写** — [PixAI Blog](https://blog.pixai.art/en/pixai-sdxl-prompting-guide-pure-landscape-object-generation/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.2、1.5
- **#1052 动漫温馨卧室/室内场景三原则：用窗户定时间季节天气（外冷内暖双色温）、写 3–4 件具体的生活小物代替 messy room、用 two-tone cel shading / hand-painted watercolor background 等动画制作媒介词压住塑料感 3D 渲染** — [The Prompt Deck](https://promptdeckai.com/cozy-anime-bedroom-prompts/) · 实测 · 许可标注:未标注 · 次要子分类:1.3、1.5
- **#1117 场景提示词“先空间后风格”A/B 实测：开头写前景/中景/背景三层及其关系，再写材质、光、机位，风格词放最后且要短；开头堆 cinematic/8K 会让房间布局被近似处理** — [ArtArch](https://www.artarch.ai/blog/ai-scene-prompt-order-space-before-style) · 实测 · 许可标注:未标注 · 次要子分类:1.5、15.1
- **#1141 室内场景五槽公式：主体（房型＋尺寸）→风格→材质（按名称）→光（光源＋方向＋时间）→机位（焦段＋角度）；系列图锁定“项目风格片段”只换房型，30–80 词最稳** — [Roomwork.ai](https://roomwork.ai/resources/ai-interior-design-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2、15.1
- **#1265 打破室内图“样板间感”：往提示词里注入“生活痕迹”（半摊开的书、坐垫压痕、散落的木屐、掀开一角的被子、枕边眼镜、半杯水、吃剩的水果），再配材质微观词（matte ceramic、linen texture）和空气介质（dust motes、volumetric light）** — [技术栈（jishuzhan.net）](https://jishuzhan.net/article/2117149502180950018) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3、10.3
- **#1364 “生活感的房间”分级写：先做一个普通的整洁房间，再按目标等级一点点加“使用过的痕迹”（读到一半的书、喝剩的马克杯、充电线、椅背上的外套）；物件要有“为什么在这里”且稍微摆歪；光用窗边亮、房间深处略暗的不均匀光；脏乱房要分污渍类型并写 not horror 防止变废墟** — [ミナ研 -AIギャル研究所-（night-rizin.com）](https://night-rizin.com/2026/05/14/ai%e7%94%bb%e5%83%8f%e7%94%9f%e6%88%90%e3%81%a7%e3%80%8c%e7%94%9f%e6%b4%bb%e6%84%9f%e3%81%ae%e3%81%82%e3%82%8b%e9%83%a8%e5%b1%8b%e3%80%8d%e3%82%92%e4%bd%9c%e3%82%8b%e6%96%b9%e6%b3%95%ef%bd%9c%e7%89%87/) · 教程/文章 · 许可标注:未标注
- **#1397 同一个场景在多张图里“像同一个地方”：地点是四个各自漂移的变量——几何（窗跳到另一面墙）、光（方向与色温变了）、材质（橡木变胡桃木、大理石纹重画）、陈设（道具出现又消失）；先认出是哪一轴漂了再改，文字钉不住房间，就先做一张定稿“场景板”当每张图的参考** — [DesignerBox（designerbox.ai）](https://designerbox.ai/blog/keep-locations-consistent-ai-shots/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5、6.4
- **#1413 室内场景要写成“给摄影师的拍摄笔记”而不是家具清单：房间类型具体到“战前公寓的窄长厨房”＋机位高度、两三种“会对光起反应”的材质（带磨损走道的橡木地板、吃掠射光的石灰墙）、一个有方向的主光与时刻、镜头备注、一两处“有人住过的痕迹”（不是人，是证据）和一行排除项；构图故意不对称，一次只改一个变量** — [Orelon](https://orelon.ai/blog/ai-prompts-interior-design-short-film-storytelling) · 实测 · 许可标注:未标注
- **#1614 室内/建筑场景按“空间类型＋主导几何＋机位与镜头＋三种关键材质＋时间与光的方向＋有没有人”写：先定机位（正面、对角、低位、抬高），材质只点名三样免得互相抢，日光要写开口、方向、软硬和影子长度，只有需要比例尺时才放人** — [krea2-wildcards（sjh9714.github.io，MIT）](https://sjh9714.github.io/krea2-wildcards/guides/krea2-interior-architecture-prompts/) · 仓库 · 许可标注:MIT · 次要子分类:1.5、2.2
- **#1651 室内场景五步公式：房间类型与用途→两三件定义空间的关键家具→三四种材质（如橡木、石材、黄铜）→写明光源与时间→相机高度与氛围；夜景要点名每一个光源，加一株植物或一本书让空间“有人住”** — [QUVIAI 学习中心（quvi.ai）](https://quvi.ai/zh-cn/learn/interior-rendering-prompts/) · 教程/文章 · 许可标注:未标注

### 1.2 户外城市与自然场景(8)

- **#305 红叶背景 11 式：公园/银杏/落叶/溪谷/庭园/夜间灯光** — [AI見本帳 『紅葉』のプロンプト見本](https://ai-mihon.com/article/20261020-a5c2ffc1) · 教程/文章 · 许可标注:未标注
- **#306 红叶词的陷阱：tunnel 会变石隧道** — [AI見本帳 『紅葉』のプロンプト見本（タグの注意点）](https://ai-mihon.com/article/20261020-a5c2ffc1) · 教程/文章 · 许可标注:未标注
- **#452 蒸汽朋克先定主角（人物或背景），再分开金属与布革、暖光与青绿** — [Mitsune SD スチームパンクプロンプト一覧](https://mitsune-ai.com/stable-diffusion-steampunk-prompts/) · 教程/文章 · 许可标注:未标注
- **#819 朱伊印花 Toile de Jouy：单色（靛蓝、黑或砖红）印在米白底上的“铜版雕刻线描田园叙事场景”，必须给出具体小场景（牧羊人、柳树、农舍、蜿蜒小河）并写 cross-hatching、no flat fills，否则会退化成大马士革花纹或平涂插画** — [PromptKoi / Mastering AI Art / Prompt Library / srefs.co](https://promptkoi.com/prompts/flux/vintage-toile-de-jouy-pattern/) · 实测 · 许可标注:未标注
- **#1001 印度婚礼/节庆照片编辑：一条提示只写一个仪式瞬间（haldi 姜黄礼、mehendi、sangeet 上 lehenga 旋成整圆、从正上方俯拍 mandap 的七步绕火 pheras、vidaai 送别；Diwali 点 diya 与灯串、Chhath 河坛黎明献祭、Sharad Purnima 月下 kheer、Dev Deepawali 瓦拉纳西河坛泥灯），写清每人穿什么、手在哪、光怎么落，并要求“冷静自然色”——避免整片橙色 golden glow 把红绸变棕、皮肤变塑料** — [WowPrompt Blog](https://wowprompt.in/blog/indian-wedding-ai-photo-editing-prompts) · 实测 · 许可标注:未标注 · 次要子分类:5.2
- **#1302 场景提示只做少量“看得见的决定”：一个主视觉焦点＋看得出的动作或位置＋把地点、时段、光源连成一句（nächtliche Straße, violettes Neonlicht von rechts, nasser Asphalt），抽象词（hochwertig、magisch、modern）换成材质/形状/光；一次只改一个变量** — [KI Bilderstellen（kibilderstellen.de，德语）](https://kibilderstellen.de/anleitungen/ki-bilder-prompt-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5、5.1
- **#1499 京都风/和风背景按主题成套写“正向＋对应负向”：神社鸟居、神社石阶、石板小巷、町家、和室缘侧、灯笼夕景、寺院五重塔、竹林、旅馆庭园九组；负向专门排除最容易混进来的现代城市、霓虹、西式建筑** — [えすなむら研究室](https://esunamura.com/research/background/) · 实测 · 许可标注:未标注 · 次要子分类:1.3、1.5
- **#1613 Seedream v3 人像按类型调 guidance_scale：证件/职业头像 7–8、环境人像 6–8、创意艺术 5–7、时尚编辑 7–9、街拍纪实 5–7、棚拍 7–9；越低越自然、越高越精致可控；脸不对称时调到 8–9，皮肤太塑料时降到 6–7 并加皮肤质感词** — [Arteza Blog（arteza.ai）](https://arteza.ai/de/blog/seedream-v3-portrait-photography) · 实测 · 许可标注:未标注

### 1.3 天气与季节(44)

- **#151 季节画四要素：服装、母题、光线、天气统一** — [りんかイラスト 季節・天気タグガイド](https://rinkaillust.com/prompt-library/guide/season-weather/?lang=en) · 教程/文章 · 许可标注:未标注
- **#152 天气天候标签 46 种一览** — [で、AIはなんて？ 天気・天候のプロンプト46種](https://ai-nante.com/weather-prompt-catalog/) · 教程/文章 · 许可标注:未标注
- **#244 雨天场景词：雨势、伞、地面、地点、情绪** — [note 紅つばき（雨の日を再現するプロンプト）](https://note.com/tubakiai/n/nd22ea083f386) · 教程/文章 · 许可标注:未标注
- **#282 天空与天气标签释义：从晴到异常天象** — [note のまど 天気のプロンプト](https://note.com/no_mad_were_here/n/ne90b4e9d50cf) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.2
- **#307 NovelAI V4 数字权重写法与四季风景配方** — [セセのAIブログ 場所・イベント・シチュエーション系プロンプト辞典](https://sese2000ai.com/location-prompt-dictionary/) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.2、17.1
- **#316 冬景基础：snowing（降雪）与 snow（积雪）二选一** — [Rinka Illust Winter & Snow Scene Prompts](https://rinkaillust.com/prompt-library/guide/winter-scene-prompts/?lang=en) · 实测 · 许可标注:未标注
- **#317 冬景五种场面组合与常见失败** — [Rinka Illust Winter & Snow Scene Prompts](https://rinkaillust.com/prompt-library/guide/winter-scene-prompts/?lang=en) · 实测 · 许可标注:未标注 · 次要子分类:1.2
- **#319 雪原白气会消失：靠暗天空和逆光把白气拉到前景** — [怠目藍成 note「白い息の美人」](https://note.com/darume_ainaru/n/na5d7cbbe0be9?hl=en) · 实测 · 许可标注:未标注 · 次要子分类:5.1
- **#360 夜景与雨街词表：夜光来源、湿路反射、雨势与道具** — [Mitsune SD 夜景・雨の街プロンプト一覧](https://mitsune-ai.com/stable-diffusion-night-rain-city-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.2、5.2
- **#404 秋天场景：autumn 只给季节感，要再写树种、落叶在哪、窗外景色** — [Mitsune SD 秋・紅葉プロンプト一覧](https://mitsune-ai.com/stable-diffusion-autumn-prompts/) · 教程/文章 · 许可标注:未标注
- **#437 赛博朋克不再千篇一律：逐个点名 3–4 个光源、写“高价×廉价”对比、用雾给描写划边界** — [AhaPrompt Cyberpunk プロンプト](https://ahaprompt.app/ja/prompts/category/cyberpunk) · 实测 · 许可标注:未标注 · 次要子分类:5.1
- **#439 樱花背景按 场所 × 时段/天气 × 开花阶段 组合** — [AI見本帳『桜』のプロンプト見本 場所・時間帯](https://ai-mihon.com/article/20260922-e57b44b5) · 教程/文章 · 许可标注:未标注
- **#449 圣诞场景三原则：点名圣诞专属物件、写出冷暖色温对比、指定媒介与年代** — [Promptkoi 12 Winter Holiday AI Prompts (2026)](https://promptkoi.com/blog/ai-winter-holiday-prompts/) · 实测 · 许可标注:未标注 · 次要子分类:1.4、1.5
- **#455 夏祭り：画面里至少要有屋台、提灯、人群之一，blurred crowd behind her 最关键** — [PixAI 夏祭り・浴衣のAIイラスト｜8月のシーン別プロンプト集](https://blog.pixai.art/ja/summer-anime-prompt-august-scenes-ja/) · 教程/文章 · 许可标注:未标注
- **#458 夏祭小物与摊位词表：りんご飴 candy apple、金魚すくい goldfish scooping、線香花火 senkou hanabi** — [itdtm Stable Diffusionで使える着物・浴衣に関する呪文](https://itdtm.com/stablediffusion-kimono-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:13.3
- **#479 星空风景：星空本身不成画，一定要放地面主角；指定“星点不拖尾”、广角与地平线位置** — [Nano Banana プロンプト集 #96 星空と天の川](https://nanobanana.jp/p/astro/) · 教程/文章 · 许可标注:未标注
- **#480 天气与天空背景词表；大雨要配头发和衣服湿透才有说服力** — [ひいらぎBooks 背景のプロンプト一覧『天気／空偏』](https://hiragibooks.com/prompt-weathersky-bg/) · 实测 · 许可标注:未标注
- **#519 浮世绘木版画风：黑色主版线框住平涂色块、只有天空一道手擦 bokashi 渐变、高视点无透视无投影** — [Visual Sandbox Ukiyo-e Woodblock](https://visualsandbox.com/techniques/print/place-and-era/ukiyo-e/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.6、8.1
- **#530 慕夏/新艺术风：一定要点名 Alphonse Mucha，否则常跑成几何的装饰艺术（Art Deco）** — [pokanop AI Prompts & Skills: Art Nouveau / Alphonse Mucha](https://pokanop.github.io/ai/prompts/images/styles/historical-cultural/art-nouveau-mucha/) · 教程/文章 · 许可标注:未标注
- **#552 图像编辑的“只改 X、其余不变”：每轮重复保留清单；多图输入按编号描述并说明谁移到哪；换光换天气只动环境** — [OpenAI Cookbook: Gpt-image-1.5 Prompting Guide](https://developers.openai.com/cookbook/examples/multimodal/image-gen-1.5-prompting_guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1
- **#582 麻胶版画（linocut）：先定黑块、纸白、可选第二色三块大面，再写刀痕方向，最后才加油墨瑕疵** — [FreeArtGen Blog: Linocut Art Prompts](https://www.freeartgen.com/blog/linocut-art-prompts) · 教程/文章 · 许可标注:未标注
- **#591 阈限空间（liminal space）：功能是“过路”、画面里没人、时间不对；单写 liminal 常带来雾、红光或怪物** — [FlashBoards: Liminal Space](https://flashboards.yaroflasher.com/learn/film-movements/liminal-space/) · 教程/文章 · 许可标注:未标注
- **#611 欧洲漫画（bande dessinée，Moebius 一路）：等粗干净黑线、线条节省、颜色淡淡地留在线内；荒漠、不可能的生物机械建筑、辽阔天空** — [FairStack](https://fairstack.ai/styles/moebius-european-bd) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.1、15.2
- **#612 太阳朋克（solarpunk）：每个生态元素都要有可见的功能（遮阴、集水、种粮、栖息地、发电），写低层步行尺度的社区日常与维修，而不是玻璃塔上贴绿植** — [PromptAtlas](https://promptatlas.co/prompts/solarpunk-art-prompt) · 教程/文章 · 许可标注:未标注
- **#648 印象派：四样都要写——可见的松散笔触、不混合的“破色”、某一刻的光与天气、户外日常题材；别加 highly detailed / 8k / sharp，它们会把画拉回照片** — [artpromptsgenerator.org / Geniea](https://artpromptsgenerator.org/impressionist-ai-art-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.4
- **#662 复古旅行海报：颜色上限就是风格本身——连纸色在内 4–6 块平涂色、硬边、无雾无景深无柔影；提示里写“印刷方式”而不是描写风景** — [PSDmate Blog](https://psdmate.com/blog/vintage-travel-poster-design-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3
- **#789 日本绞染 Shibori：只写 shibori 会得到泛泛的蓝色花纹，必须点名技法——板缔 itajime（折叠夹板，几何方块/三角镜像留白）、岚 arashi（缠杆压褶，斜向风雨条纹）、蜘蛛 kumo（揪起扎紧，同心蛛网圈）、鹿子 kanoko（小点）；留白边缘要有不规则的渗色，完美对称和激光切边是最常见的假** — [PromptKoi / MFA Boston / Pixova / Magic Eraser / Pattern Weaver](https://promptkoi.com/prompts/stable-diffusion/shibori-folded-indigo-cloth/) · 教程/文章 · 许可标注:未标注
- **#800 藏传唐卡 Thangka：要写清“媒介+线+色+边框”——矿物颜料画在上浆打磨的棉布上、细金线压在平涂的青金石蓝与孔雀石绿之上、程式化卷云与雪山、严格对称、织锦装裱边；宗教图像（本尊、坛城、手印、经文）不能凭空拼造，借风格时把形式语言放在山水、云、鹿、鹤上** — [Director's Lookbook / videocue / styleatlas 风格谱](https://directorslookbook.app/look/tibetan-thangka/) · 实测 · 许可标注:未标注 · 次要子分类:8.1
- **#825 硬石镶嵌 Pietra dura：画面要由“按形体轮廓切开的整块天然宝石片”拼成——点名石材对应颜色（孔雀石绿、青金石蓝、红玉髓红、玛瑙层纹、雪花石膏高光），写出每块石头自己的纹理和发丝般的接缝，再选传统：佛罗伦萨 commesso 是黑大理石底、莫卧儿 parchin kari 是白大理石底；否则只会出平涂色块或普通马赛克** — [MagicEraser / Midlibrary / Design Style Book](https://magiceraser.live/en/blog/how-to-create-pietra-dura-effect-with-ai) · 教程/文章 · 许可标注:未标注
- **#1009 四季“空气感”短语库：春（cherry blossom petals swirling in the breeze、sunlight filtering through cherry blossoms、raindrops on cherry blossom petals、moist spring air、delicate young leaves glowing in the sunlight）/ 夏（dazzling midsummer brightness、cool shade beneath lush green trees、towering white thunderclouds、after a summer downpour、golden sunlight illuminating puddles）/ 秋（muted brown and golden autumn tones、long shadows stretching across the field、chilly autumn afternoon air、dry fallen leaves rolling along the pavement）/ 冬（snowflakes swirling around streetlights、cool bluish winter morning light、visible breath、crisp and clear winter morning air）** — [のぷろぐ (noplog)](https://noplog.com/blog/2026/10/25/seasonal-atmosphere-prompts/) · 教程/文章 · 许可标注:未标注
- **#1071 动画背景按前景/中景/远景三层写：前景给纵深（栏杆、树叶、窗框、飘落粒子），中景是主场所，远景给尺度（天际线、山、云、远处灯火）；写材质与光源而非“美丽城市”，复杂背景先单独出图、人物最后加并写清站位** — [Moescape AI Blog](https://docs.moescape.ai/moescape-blog/how-to-create-anime-backgrounds-with-ai-cities-fantasy-worlds-and-cinematic-scenes) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.4、1.5
- **#1088 奇幻场景（酒馆/地城/遗迹）提示：至少写三层纵深（前景细节、中景焦点、背景氛围），再定光源与时间、一种天气/空气粒子、是否有人物（无/小剪影/单个显眼人物）；每个建筑元素配一个“内容物”防空房间，每个情绪词都换成具体可见画面** — [DND Prompt Forge](https://dnd.whatai.me/scene-guide) · 教程/文章 · 许可标注:未标注
- **#1100 系列场景先写「世界设定表」再出图：锁定建筑天际线、色板（hex+饱和度）、材质与磨损、布光语言、镜头语言、地理布局、文化与标识、天气氛围八个维度，每个维度做成固定词组，每条提示都原样注入** — [ingoStudio](https://ingostudio.com/filmmaking/worldbuilding/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5、2.3
- **#1162 环境/场景提示词三步法：具体地点类型+三层纵深与一个尺度参照，再加时间天气和两处“有人生活过”的痕迹；堆 epic/vast/breathtaking 只会得到千篇一律的明信片** — [Mahsan（mahsan.app）](https://mahsan.app/library/ai/environment-prompts/) · 教程/文章 · 许可标注:未标注
- **#1218 环境/背景四层结构：前景锚点（左下三分点的小屋、石头）→中景动线（蜿蜒小路、远处羊群）→背景层叠（“ridges fading into haze”）→大气层（薄雾、尘埃光点）；画面发平时先问“缺了哪一层”，十有八九是大气** — [Dynamic Duniya（dynamicduniya.com）](https://dynamicduniya.com/tutorials/prompt-engineering/prompt-engineering-for-image-generation/creating-backgrounds-landscapes-and-environments-with-ai) · 实测 · 许可标注:未标注 · 次要子分类:2.4
- **#1248 生活感客厅背景：先定沙发、窗、电视、矮桌四件的位置作骨架，再选一个“主题小物”（被炉、全家福、唱片机等）当主角，其他家具当配角；时间靠 morning/night/sunset、天气靠 rainy/snow outside 切换，并在沙发前留空地放人物** — [flosynvia（flosynvia.com）](https://flosynvia.com/2026/10/13/7793/) · 实测 · 许可标注:未标注
- **#1286 场景像舞台布景：回答“哪里＋什么时候”，写具体地点、时间或季节，再加一两个背景细节让场景显得完整，不要堆几十个小物件；写不清就从“平视中景”起步** — [AI World HQ（aiworldhq.com，西班牙语）](https://aiworldhq.com/es/article/how-to-write-a-gemini-image-prompt-that-gets-close-to-what-you-picture) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5
- **#1422 无人背景图把“场所”写成“手前・中ほど・奥＋左右”的摆放清单（不是只写“教室”“森”）：24 个场所实测 19/24 完全照做，文字与人全部没出现；常见偏差是数量（“三列桌”出了四列，要写“横三纵三”）、自动加东西（观叶植物、远处第二座城、小行星带），对策是写“除了〇〇什么都不放”“看得见的只有这些”** — [Alice in Sandbox](https://aliceinsandbox.com/make/ai-background-places/) · 实测 · 许可标注:未标注 · 次要子分类:1.2
- **#1436 日本便利店场景三要素：店内溢出的强荧光灯与店外黑暗的反差、大面玻璃与自动门的透明和倒影、日本特有细节（门口垃圾桶、杂志架、广告旗“のぼり”、缴费告示、自动售货机、热食柜、复印机、ATM、伞架）；只写 convenience store 常出美式加油站小店，要把 Japanese 放在开头** — [未来図書館（ai-gazouseisei.hatenablog.com）](https://ai-gazouseisei.hatenablog.com/entry/ai-image-generation-japanese-convenience-store-background-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.2、1.5
- **#1539 雨夜霓虹“电影剧照”场景四句就够：一个简单主体（一人一件长风衣）、地点四要素（雨、霓虹、小巷、夜）、积水倒映招牌、侧逆的轮廓光＋浅景深；换场景时保留三样——单一主体、一块会反光的表面、一束有方向的硬光** — [Slloy](https://slloy.com/blog/cinematic-neon-film-still) · 实测 · 许可标注:未标注 · 次要子分类:1.5、2.3
- **#1586 服装用“wearing＋具体单品＋颜色＋材质＋版型”的英文写，按风格（休闲/正装/和装/制服）和季节成套给，配饰与发型、道具一起统一调性；只换上衣用局部重绘写“change top to …, keep skirt unchanged”，换衣不换姿势用 ControlNet 姿势参考** — [すうルーム（suu-room.com）](https://suu-room.com/stable-diffusion-fuku-prompt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.1、4.2
- **#1603 奇幻酒馆场景按“建筑结构→材料与家具→光源→人物活动→镜头与画幅”写满：细节要“有用途”才可信（斗篷挂在门口、食物配合适器皿、旅人靠在壁炉边、吧台给店主留通道）；大厅用 16:9＋24/28mm，私密小空间或高挑壁炉用 4:5/9:16；同一酒馆出多张就锁定壁炉、吧台、梁柱、楼梯、窗位只换时间天气人物机位** — [aibody.art（suno.aibody.art）](https://suno.aibody.art/50-fantasy-tavern-scene-prompts-for-ai-image-generators/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.4、2.3
- **#1619 环境定场镜头按“前景/中景/背景＋建筑身份＋使用痕迹＋天气空气＋关键物件＋机位＋光源与阴影形状＋色板”写：用三个具体地点细节替代泛称（“裂开的绿瓷砖、熄灭的发车牌、长椅下积水”胜过“废弃车站”），要让空间“可以走进去拍戏”** — [Aelia Vision（aeliavision.com）](https://aeliavision.com/prompt-templates-guide/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5、2.4
- **#1635 场景只写“会影响出图的东西”：前景/中景/背景各写功能（前景毛毯强烈虚化、焦点在角色脸上、背景雪林极度虚化），光写成“唯一光源在哪、哪里亮哪里暗、亮部有无光晕”，用“朝窗的一侧/前景/画面上部”代替容易被搞反的左右** — [Flick Docs（flick.art）](https://flick.art/fr/docs/Image-Generation-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5

### 1.4 奇幻与节日主题(5)

- **#261 奇幻场景样例：图书馆魔女 / 沉没遗迹 / 哥特城堡** — [SirenRender Library Witch（4 seeds）](https://prompts.sirenrender.com/illustrious/library-witch/) · 实测 · 许可标注:未标注
- **#293 万圣节基础标签：南瓜/糖果/装扮/头饰** — [rin87 ハロウィンイラストのプロンプト集](https://rin87.com/halloween-prompt/) · 实测 · 许可标注:未标注
- **#296 节日插画五要素模板：主角/动作/场所/画风/色与比例** — [フルスタック・デザイナー ハロウィンAI画像プロンプト12選](https://engineering.webstudio168.jp/blog/ai-media/halloween/) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.1
- **#635 奇幻地图：公式“风格 + 地理内容 + 细节”，只放 3–5 个核心元素；世界图用斜俯视（oblique）、战斗图用正俯视加网格；地名留空框，后期再排字** — [FluxNote](https://fluxnote.io/guides/fantasy-maps-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.1
- **#960 “画得好看却不像万圣节”的静默失败：七要素按“大到小”固定顺序（Framing 起头），其中 Halloween detail 槽最关键——不写就只是秋天傍晚；放 2–3 种具体小物（a bowl of candy、paper bats、carved jack-o'-lantern）并让人物动作与小物关联；一次只改一个词再对比** — [りんかイラスト AIニュース (rinkaillust.com)](https://rinkaillust.com/prompt-library/news/ai-news-halloween-anime-prompt-formula/) · 实测 · 许可标注:未标注 · 次要子分类:1.3

### 1.5 场景设计方法与背景标签(26)

- **#87 Jio7 分类库：场景/背景高频词** — [Hugging Face Jio7/danbooru-tags-classified (MIT)](https://huggingface.co/datasets/Jio7/danbooru-tags-classified) · 标签表/词频 · 许可标注:MIT · 次要子分类:1.1、1.2
- **#184 场景概念图：先铺路线，再分前中后三层** — [ArcLoop Handbook（Anime Scene Concept Art Prompt Guide）](https://arcloop.ai/handbook/en-US/scene-concept-art-prompt-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4
- **#211 背景标签 119 种三种子实测：哪些稳** — [FreeCraftLog 背景プロンプト一覧119種](https://freecraftlog.com/comfyui-background-variations-complete-guide/) · 实测 · 许可标注:未标注
- **#260 Illustrious 背景 24 标签实测：地点词最稳，纯色背景反而不稳** — [SirenRender Illustrious Background Prompts（24 tags tested）](https://prompts.sirenrender.com/illustrious/background-prompts/) · 实测 · 许可标注:未标注
- **#352 咖啡馆场景：cafe + 两三个小物 + 只定一个时段** — [りんかイラスト カフェのプロンプト](https://rinkaillust.com/prompt-library/guide/cafe-scene-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3
- **#493 Seedream 参考图与多图：写清“从参考图取什么 + 新场景是什么”，涂鸦/框选标位置，用“a series / 几张”触发组图** — [BytePlus ModelArk Seedream 4.0-4.5 prompt guide（图生图/多图）](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedream-4-0-5-0-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#500 建筑场景的材料与配景：材料按产品名点两三种，人物只做比例尺（远处剪影、背影），配景一两件就够** — [Prompt Architects 30 Architectural Rendering Prompts（材料与配景）](https://prompt-architects.com/blog/283-30-ai-prompts-for-architectural-rendering-and-visualisation) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.2、6.1
- **#514 水中摄影标签实测：underwater 最稳，pool/ocean 后缀切场景，submerged 只是浅水，deep ocean 类深海暗调做不出来** — [かわいいプロンプト研究所 水中撮影を出すプロンプト（実験）](https://kawaiipromptlab.com/tips/underwater-photography-test/) · 实测 · 许可标注:未标注
- **#525 双重曝光要写成三层：清晰侧脸轮廓、轮廓内只填一个场景、干净浅色背景** — [WowPrompt Double Exposure AI Photo Prompts](https://wowprompt.in/blog/double-exposure-ai-photo-prompts) · 教程/文章 · 许可标注:未标注
- **#526 双重曝光的“容器”关系与混合方式：写轮廓“包含”场景，而不是两者“重叠”；用效果描述代替图层模式名** — [Floniks Prompting Double-Exposure and Composite Effects](https://floniks.com/learn/prompting/prompt-for-double-exposure) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.4
- **#616 Stable Diffusion 3.5：自然语言和关键词两种写法都可用；描述场景时按空间顺序“走一遍”，最后写风格；Medium 版画人像有时比 Large 好** — [MonAI Wiki / Stability AI API docs](https://wiki.monai.art/en/tutorials/prompting_SD3-5) · 实测 · 许可标注:未标注 · 次要子分类:8.1、17.3
- **#646 模切贴纸（die-cut sticker）：把“die-cut sticker, thick white border”放最前，模型才会从“画场景”切到“设计一个物件”；一张只放一个主体，背景用浅灰而不是白** — [DreamDrive / BananaBanana](https://www.dreamdrive.ai/learn/midjourney/midjourney-sticker-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.1、15.1
- **#673 透明底出图（Qwen-Image-2.1 RGBA）：开头固定写“This is an RGBA image with transparency.”，只描述主体不描述场景；别写棋盘格、白底或落地投影，否则会画出不透明背景** — [Pellucen / Qwen 模型卡](https://pellucen.com/qwen-image-2-1/prompt-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.1
- **#679 体素场景：整张图只用一种体素尺度，细节靠“方块怎么摆”而不是混用更小的格子；三到六个主轮廓、缩略图可读，负面压掉平滑低多边形与像素贴片** — [PromptAtlas](https://promptatlas.co/prompts/voxel-art-prompt) · 教程/文章 · 许可标注:未标注
- **#851 动漫双人/情侣图的写法：先给“清楚的简报”而不是更长的提示——锁定一段固定角色块（发型、标志物、服装）每张原样粘贴，只改场景和动作行；用三角站位避免“两张单人照拼一起”；先写光再写情绪；漫画分格逐格单独生成；手部特写和远景二选一** — [Visual Sandbox](https://visualsandbox.com/blog/anime-pic-couple/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1
- **#952 职业头像系列的构图清单（imageat 厨师/牙医/律师/护士/房产经纪/喜剧演员合并）：clean studio、工作场景（restaurant pass、bright interior）、window-lit、arms-folded classic、hands lightly on a work surface、quiet action、dark editorial profile、press-kit portrait with negative space、three-quarter turn、seated lean、open-jacket standing、subtle hands-in-frame、local-neighborhood background、team-consistent 统一背景与光** — [imageat Blog](https://imageat.com/blog/chef-headshots-ideas-poses-what-to-wear) · 实测 · 许可标注:未标注 · 次要子分类:2.1、2.3
- **#974 背景词会给衣服“调色”：纯白底被当成冷白棚光，浅暖色衣服（燕麦、驼色）被压成灰——驼色羊绒衫白底 RGB 193/179/162 → 米白底 205/184/148；底色往衣服颜色同侧靠；深色衣服用白底反而干净；品类配底：羊绒/真丝用浅灰或米白纯色无缝底（场景底会吃掉针织纹理），运动装/冲锋衣用街头或场馆虚化** — [FlowPix AI 提示词工程](https://www.flowpixai.com/prompt-engineering/cymtaibjms.html) · 实测 · 许可标注:未标注 · 次要子分类:1.2、2.3
- **#1005 FLUX 3 多参考编辑（官方文档）：最多 10 张图，按位置称呼 image 1 / image 2…且每次用同样的词；给每张图明确角色（Subject 要认得出的人/角色、Product 保形保色保标签、Setting 场景、Style 色板/媒介/质感/光），并写清它们怎么组合（the woman in image 2 sits on the swing in image 1, with the cat from image 3 on her lap）；底图放第一张（aspect_ratio auto 跟随 image 1）；没有编辑模式、遮罩或强度参数，全靠指令** — [Black Forest Labs Docs](https://docs.bfl.ml/guides/prompting_editing_multi_reference) · 教程/文章 · 许可标注:未标注
- **#1012 手机商品照“诚实”修图：编辑指令一步只改一处并写检查点（Replace the background with pure white (#FFFFFF). Keep the product and its natural contact shadow unchanged.）；分清可接受（换背景、去灰尘、平衡光线、拉正、移除道具）与失实（改颜色、给二手货去划痕、抹平质感、添加功能）；颜色须与日光下实物一致；生活方式场景图要让商品保持原样、只围绕它造景** — [The Prompt Index](https://www.thepromptindex.com/prompt/1359-ai-edit-prompts-to-fix-phone-product-photos-honestly) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、15.2
- **#1206 建立镜头（establishing shot）：让场景当主体——写“extremely wide establishing shot showing the entire location”、多栋建筑/全貌可见、人物“tiny in the distance”，并用前景引导物（台阶）把视线带入** — [MoodNode Prompt Library（moodnode.ai）](https://moodnode.ai/tools/prompt-library/p/establishing-shot) · 教程/文章 · 许可标注:未标注
- **#1314 场景要有故事感：构思顺着直觉、写提示词顺着“最容易坏的地方”——先钉硬关系（人数/左右/身份/谁递谁接），再写可见证据（动作停在哪一刻、道具、痕迹、视线），再写构图任务，最后才是风格氛围；“孤独、不舍”要翻译成镜头拍得到的东西** — [南鸢 nuyoah 知识库（knowledge.nuyoahonline.com）](https://knowledge.nuyoahonline.com/knowledge/k_fc189ba0) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4、13.1
- **#1317 汗水强度实测：sweaty、perspiration on skin、post-workout sweat 三者效果几乎一样（只是皮肤微亮），只有 dripping sweat 会出现脸部和锁骨的可见汗珠；健身房背景比白底更能“解释”汗；sweaty 与 oiled body 按场景语境选** — [Kawaii Prompt Lab（kawaiipromptlab.com）](https://kawaiipromptlab.com/en/tips/sweat-descriptor-test/) · 实测 · 许可标注:未标注
- **#1349 让场景自己讲故事（“这里发生了什么？”）：摆两三件只有发生过某事才说得通的物件、同一地点的前后两种状态、用光与路径把视线引到故事点、不用文字解说、让空间与它的历史一致（磨损、灰尘、锈迹、补过的家具）；道具越少越清楚，一件矛盾的新物件就会破坏历史感** — [AI Game Dev（aigamedev.ai）](https://aigamedev.ai/tutorials/environmental-storytelling-examples/) · 实测 · 许可标注:未标注
- **#1451 图书馆/书房场景按“尺度与建筑→风格→光→生活痕迹道具→机位”五层写：书架是重复的直线结构，必须先给规模（多层中庭/落地书架/阁楼小书房）才稳；书脊写“模糊、不可读”，加人物时给每个人不同的外貌与动作并写“不要同一张脸”** — [Carat Prompt Gallery（carat.im）](https://carat.im/en/prompt-gallery/library-bookshelf) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#1483 场景描述公式：时间地点＋一个空间锚点（门/楼梯/柜台/窗/车）＋一个影响人物行动的环境条件＋一个会改变的视觉事实；“压抑/繁华”这种氛围词翻译成低天花板、半熄的灯、关着的卷帘门** — [StarVeil AI](https://starveilai.com/zh/blog/ai-comic-scene-description-template) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3、15.1
- **#1515 地铁车厢场景按“通道中轴＋导线＋冷荧光＋背景乘客”搭：机位站在车厢中央通道、胸口高度，金属立杆、顶部扶手和天花板灯带向后门汇聚成隧道纵深；冷青色荧光为主、远处一点暖色，几位坐着的乘客虚化不互动；服装颜色呼应车厢光色** — [Alici](https://alici.ai/formulas/media/kakudrop/a33a6834-048d-4fef-ba5b-0ff1e675469d-chain-of-turns-subway-ai-portrait) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3、6.1

## 2 景别构图(220 条)


### 2.1 景别与取景(18)

- **#6 景别与角度分轴 + 近景不写脚部（Anima/Illustrious 构图规则）** — [note.com mono.works](https://note.com/tasty_cougar8018/n/n713f5a8c1218) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2、15.1
- **#7 cowboy shot：最万能的取景** — [りんかワールド Prompt Library](https://rinkaillust.com/prompt/cowboy-shot/) · 教程/文章 · 许可标注:未标注
- **#8 NovelAI 构图心法：“把相机放哪”** — [マヨナカログ](https://mayonaka-blog.com/novelai-composition/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#9 构图词典：景别/角度/朝向/配置/景深分类** — [LULINAworks 构图词典](https://lulinaworks.com/dictionary/composition) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2、2.3、2.4
- **#13 强调部位/取景标签实测差异** — [ゲーム開発65535](https://gamedev65535.com/entry/prompot_position/) · 实测 · 许可标注:未标注
- **#48 景别阶梯：portrait→full body→wide shot（Danbooru 体系）** — [Danbooru Wiki (社区维基，无明确开源许可，仅摘要+短标签)](https://danbooru.donmai.us/wiki_pages/tag_group:image_composition) · 社区维基 · 许可标注:无明确许可(仅摘要/链接)
- **#49 NovelAI 文档：取景/视角标签与取景陷阱** — [NovelAI Docs (官方文档，版权保留，仅摘要+短标签)](https://docs.novelai.net/en/image/tutorial-charactercreation/) · 官方文档 · 许可标注:官方文档版权保留(仅摘要) · 次要子分类:2.2
- **#60 Anima 指南：相机块 + 空间散文** — [Civitai 公开文章 (无明确许可，仅摘要+短标签)](https://civitai.com/articles/35368/the-ultimate-anima-prompting-guidebook-all-you-need) · 教程/文章 · 许可标注:无明确许可(仅摘要/链接) · 次要子分类:2.2、2.3
- **#138 景别/视角/镜头类型中文词典** — [阿里云百炼 文生图提示词指南](https://www.alibabacloud.com/help/zh/model-studio/text-to-image-prompt) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2、2.3
- **#320 前景虚化 blurry foreground：先写景别再加** — [Rinka Illust blurry foreground 解説](https://rinkaillust.com/prompt/blurry-foreground/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3、2.4
- **#870 景别（被摄体大小）8 种：portrait、upper body、cowboy shot、full body、lower body、head out of frame、eyes out of frame、feet out of frame——裁掉的部位要同时从角色标签里删掉（比如裁眼就删眼色和刘海），否则模型会把它塞回来；全身这种远景脸会崩，配 Hires.fix 或 ADetailer** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/subject-size-guide/) · 教程/文章 · 许可标注:未标注
- **#1166 多张连续镜头保持一致：五行“连续性表”（地点与时间、主光、角色不变量、每镜动作、禁止项）作为“世界前缀”逐字复制，只改“镜头后缀”的景别与动作** — [Frank Houbre（frankhoubre.com）](https://frankhoubre.com/en/blog/comment-creer-scenes-coherentes-plusieurs-plans-ia) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3
- **#1233 景别细到“裁在哪里”：Cowboy Shot 裁大腿中段、Medium Long Shot 裁膝上、Choker Shot 只留眉毛上方到嘴下方、Italian Shot 只拍双眼；机位高度再单列（ground/knee/hip/shoulder-level），并按景别配焦段（广角 14–24mm、中景 35–50mm、特写 85–135mm、微距 100mm）** — [Touhfa Blog（touhfa.art）](https://touhfa.art/blog/thumbnails/ai-camera-angles-guide/) · 教程/文章 · 许可标注:未标注
- **#1570 下装按“版型＋颜色/图案＋材质＋品类＋细节”五格写（high-waisted, light blue, denim, skinny jeans, ripped at the knees）：牛仔、西裤、半裙、短裤、运动裤各有一套常用英文名；腿脚老画坏时改用全身或半身景别并在负面写 malformed legs** — [skyanman（Tistory 博客）](https://skyanman.tistory.com/199) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.2、6.7
- **#1576 景别用“画框边缘落在哪”来定比 medium 更准（framed from the waist up / head to toe），并把一场戏写成镜头清单：远景交代地点→近景随情绪推进→用插入特写（insert）或主观镜头打断节奏；每个镜头只改景别、角度、运动中的一两项** — [CinemaDrop（cinemadrop.com）](https://www.cinemadrop.com/blog/types-of-camera-shots) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#1598 雨后湿发特写按六块写：主体与视角（侧脸特写）→ 头发与贴肤（深色湿发自然黏在皮肤上、不刻意造型）→ 面部水分（清晰细小水珠＋薄薄一层自然反光）→ 眼唇（真实眼部反光、唇部湿润但自然）→ 光线色调背景（柔光、偏冷、浅灰白虚化光斑）→ 风格清晰度（写实、超清、电影感直出）** — [KGQ.AI（kgq.ai）](https://kgq.ai/zh/prompt/prompt_bGmSYSp8YS4r0zaT) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3、2.3
- **#1608 构图先定“用途”再写镜头：按“图片用途→景别→机位高度→主体位置→留白→禁止裁切”的顺序写；主体位置、留白大小、留白里不许出现什么要拆成三句，裁切条件要点名“脸、手、关键物件不裁”，每次只改一个轴对比** — [gem.tips（gem.tips）](https://gem.tips/gpt-image-2-composition-camera-guide/) · 实测 · 许可标注:未标注 · 次要子分类:2.2、2.4
- **#1638 汗珠与湿润质感靠“镜面高光＋毛孔透过水膜”来写：specular highlights 告诉模型光如何在湿表面反射，再配局部特写（额头）、可见毛孔、盐粒结晶和高速摄影感；全局只写 photorealistic、4k 只会得到塑料皮肤** — [AIPromptHub Blog（aiprompthub.ai）](https://www.aiprompthub.ai/blog/12-grok-prompts-realistic-skin-textures-high-quality-portraits) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1

### 2.2 机位与视角(71)

- **#1 镜头角度 vs 景别：两个独立维度** — [Runway Resources](https://runway.com/resources/ai-camera-angle-shot-type-tips) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.1
- **#2 垂直角度：from above / from below / 鸟瞰 / 虫瞻** — [Promgrammer Camera Angles](https://www.promgrammer.com/en/guides/camera-angles) · 实测 · 许可标注:未标注
- **#3 倾斜与叙事视角：dutch angle / over the shoulder** — [Promgrammer Camera Angles](https://www.promgrammer.com/en/guides/camera-angles) · 教程/文章 · 许可标注:未标注
- **#5 七种视角对照：close-up/full body/cowboy shot/from above/side/below/behind** — [Aiarty SD Perspective](https://www.aiarty.com/stable-diffusion-prompts/stable-diffusion-perspective-prompts.htm) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.1
- **#45 from below / from above 仰俯视角定义** — [Danbooru Wiki (社区维基，无明确开源许可，仅摘要+短标签)](https://danbooru.donmai.us/wiki_pages/from_below) · 社区维基 · 许可标注:无明确许可(仅摘要/链接)
- **#46 dutch angle / sideways 倾斜构图** — [Danbooru Wiki (社区维基，无明确开源许可，仅摘要+短标签)](https://danbooru.donmai.us/wiki_pages/dutch_angle) · 社区维基 · 许可标注:无明确许可(仅摘要/链接)
- **#52 观看方向 × 角度 × 景别 × 视线 的五要素公式（UruruAILab）** — [UruruAILab 公开页 (无明确许可，仅摘要+短标签)](https://ururuailab.com/sd-prompt-pose/) · 教程/文章 · 许可标注:无明确许可(仅摘要/链接) · 次要子分类:7.3
- **#79 xoxxel/camera-prompts：40+ 镜头角度词汇表** — [GitHub xoxxel/camera-prompts (license 不明，仅链接+要点)](https://github.com/xoxxel/camera-prompts) · 仓库 · 许可标注:无明确许可(仅摘要/链接) · 次要子分类:2.1
- **#80 kindanai：25 种视角词有效性对照（实写系模型）** — [kindanai.com 公开页 (无明确许可，仅摘要+短标签)](https://kindanai.com/prompt-compare-angle/) · 实测 · 许可标注:无明确许可(仅摘要/链接)
- **#82 ffdkj 热度榜：视角/景别标签 + 中文名** — [GitHub ffdkj/ffdkj-Danbooru_Tag-Chinese-English-Translation-Table (MIT；数值为 2026-10-24 抓取的 post_count)](https://github.com/ffdkj/ffdkj-Danbooru_Tag-Chinese-English-Translation-Table) · 标签表/词频 · 许可标注:MIT · 次要子分类:2.1
- **#166 from inside / from outside 与肩越镜头** — [スタジオ真榊 画像生成プロンプト大辞典（illustrious向け）（画角/構図）](https://studiomasakaki.com/articles/10051055/) · 教程/文章 · 许可标注:未标注
- **#187 SD 构图十基础：仰拍/俯拍/平视/鸟瞰/拉近拉远** — [note Carrera（構図編：カメラ視点と構図の基本10選）](https://note.com/carrera_ai_lab/n/n40c7a5b4813e?hl=en) · 教程/文章 · 许可标注:未标注
- **#236 角度词的“字面污染”：worms eye / birds eye / hero view** — [Medium Edmond Yip（Control of Camera Distance and Angles）](https://medium.com/stablediffusion/stable-diffusion-enables-the-control-of-camera-distance-and-angles-using-prompts-53ca4d1c9981) · 实测 · 许可标注:未标注
- **#325 伞的角度与雨景细节：伞下不湿、水滴从伞缘落、透明伞要写透过去看到什么** — [AI TOOL LAB AI画像で傘を差すと崩れる 柄と手の指定（角度と雨）](https://aska-if.com/2325.html) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3
- **#401 羽翼 11 种：羽的种类标签 + 颜色/大小，斜后方三分之四视角最能看到翼根** — [AI見本帳『羽』のプロンプト見本 11種](https://ai-mihon.com/article/20261008-be9f96f1) · 教程/文章 · 许可标注:未标注
- **#415 电影景别 10 档 + 角度 10 种：每个角度对应一种情绪读法** — [GitHub OSideMedia/higgsfield-ai-prompt-skill（MIT）image-shots](https://github.com/OSideMedia/higgsfield-ai-prompt-skill/blob/main/skills/higgsfield-image-shots/SKILL.md) · 仓库 · 许可标注:MIT · 次要子分类:2.1
- **#416 静止图里的“镜头运动”：dolly zoom、rack focus、bullet time 用来暗示动感** — [GitHub OSideMedia/higgsfield-ai-prompt-skill（MIT）camera movements](https://github.com/OSideMedia/higgsfield-ai-prompt-skill/blob/main/skills/higgsfield-image-shots/SKILL.md) · 仓库 · 许可标注:MIT · 次要子分类:2.1、2.3
- **#438 赛博朋克构图与组合：人物＋服装＋动作＋背景＋光，背景图只要 场所＋设施＋光** — [Mitsune SD サイバーパンクプロンプト一覧](https://mitsune-ai.com/stable-diffusion-cyberpunk-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4
- **#489 等角图要写成“作图规则”而非看起来像：垂直边全平行、无消失点；系列化固定角度、光向、配色三句** — [Morphic アイソメイラストのプロンプト集](https://morphic.com/jp/resources/prompts/isometric-illustration-prompts) · 教程/文章 · 许可标注:未标注
- **#502 把分镜的一格转成出图提示：同一角色设定 + 场所 + 景别 + 人物位置 + 机位 + 表情 + 视线 + 留出对白框空位** — [AI漫画アトリエ AI漫画のコマ割りの作り方（逐格提示）](https://aimanga-atelier.com/ai-manga-panel-layout/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.1、7.1
- **#503 动感姿势 LoRA 的配套词：dutch angle、foreshortening、motion blur、from above/below、blurred foreground** — [Diffus Action SDXL V0.5（Zovya）](https://www.diffus.me/models/action-sdxl-v0-5) · 教程/文章 · 许可标注:未标注
- **#515 水上与水中动作词表：仰浮、水中漂流、潜入、仰面下沉、只露出头部，配合补强词与前景虚化** — [で、AIはなんて？ 泳ぎや水上・水中アクションのプロンプト集](https://ai-nante.com/swimming-prompt-collection/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3、2.4
- **#541 移轴微缩（tilt-shift）：只写 tilt shift 常被理解成“相机歪了”，要写高机位俯视 + 中间一条横向清晰带 + 上下强虚化** — [ZOOOP: Tilt Shift — The Miniature Effect and Straight Buildings](https://zooop.ai/glossary/look/tilt-shift) · 教程/文章 · 许可标注:未标注
- **#545 航拍机位要写“高度 + 俯角”：nadir（正下方）出图案，30–45° 斜俯出纵深；只写 bird's eye view 会变成游戏俯瞰图** — [PromptMake: Camera Angle Prompts for AI Images](https://promptmake.net/blog/camera-angle-ai-prompts) · 教程/文章 · 许可标注:未标注
- **#546 正俯航拍的立体感来自影子：40 米垂直向下写低角度晨昏阳光与长影，说清图案由什么组成，边到边全清晰** — [Visual Sandbox: Drone photography](https://visualsandbox.com/techniques/photography/photographic-genres/drone-photography/) · 教程/文章 · 许可标注:未标注
- **#556 Knolling 与平铺（flat lay）要先分清：knolling 全部 90° 对齐、等距网格、按类排序、纯色底；flat lay 可斜放、有道具与纹理底** — [Floniks: Prompting Knolling and Flat-Lay Layouts](https://floniks.com/learn/prompting/prompt-for-knolling-and-flatlay) · 教程/文章 · 许可标注:未标注
- **#573 让主体“读起来巨大”的六种尺度线索：已知尺寸参照物、贴地仰拍、广角贴近、前景遮挡、远端大气雾化、出画** — [Versely Blog: Scale cues that make a subject read as huge](https://www.versely.studio/blog/scale-cues-that-make-a-subject-read-huge) · 教程/文章 · 许可标注:未标注
- **#614 包豪斯海报：只用红黄蓝三原色加黑、圆方三角、粗黑条、不对称网格的张力平衡、几何无衬线小写字、米白纸；不是普通扁平企业图形** — [Director's Lookbook](https://directorslookbook.app/look/bauhaus/) · 教程/文章 · 许可标注:未标注
- **#625 低多边形（low poly）：一定要写 flat-shaded、faceted、no texture，否则会被抹成光滑的普通 3D；单一主体、三分之四视角、纯色背景、均匀光** — [AI Sculptor / Meshy Docs](https://aisculptor.io/prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4
- **#705 立体主义（Cubism）：先点名 3–6 个必须认得出的形体再加碎裂度，多视角同屏、平面互相矛盾并压扁空间；它不是低多边形 3D 切面** — [PromptAtlas / Director's Lookbook](https://promptatlas.co/prompts/cubism-art-prompt) · 教程/文章 · 许可标注:未标注
- **#708 波斯细密画（Persian miniature）：高俯视、层层往上堆的平面空间、没有消失点；用矿物颜料色名（青金石蓝、朱砂、孔雀石绿、藏红金）加金箔与花卉阿拉伯纹边框** — [Director's Lookbook / Pokanop](https://directorslookbook.app/look/persian-miniature/) · 教程/文章 · 许可标注:未标注
- **#735 机顶直闪编辑风（direct flash editorial）：一盏闪光灯在机顶直打、不加柔光不反射，白天按天空曝光让蓝天保持深色、黄昏环境光欠一档；身后硬影是画面一部分，广角贴近低机位、构图故意“有点错”** — [Omoro Direct Flash Editorial / imageat](https://www.omoro.io/photography/direct-flash-editorial) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3、5.2
- **#754 德国表现主义电影（Caligari 风）：要写“布景本身是歪的”——倾斜的墙、锯齿形不对称建筑、画在墙和地上的阴影，加极端黑白反差；只写 Dutch angle 会得到一个普通房间配斜机位** — [Visual Sandbox / Imaginode / Wikipedia](https://visualsandbox.com/techniques/cinema/genre-looks/german-expressionism/) · 教程/文章 · 许可标注:未标注
- **#770 爱德华·霍珀（Edward Hopper）式画面：用几块大矩形（墙、窗、路面、天空）搭底，再放一条斜线（投影、屋檐或吧台边）带动视线；只用一个定向光（低角度阳光、窗光或单盏灯）拉出长而硬的影子，删掉多余细节、留大片空白，人物独处、安静、不看镜头** — [Made Good Designs / Quiet Canvas / prompt-inspiration.com](https://madegooddesigns.com/edward-hopper/) · 实测 · 许可标注:未标注 · 次要子分类:5.1、8.4
- **#791 错视画 Trompe-l'œil / “破框”构图：先写清一个平面载体（广告牌、窗框、手机屏、画框、墙面），再写主体越过边界的具体动作（探身、伸手、踏出、一角翻出），配低机位强制透视和夸张的近大远小；成败在于单一光源下的接触阴影和投到画框外的投影** — [DIVE / ArtStyles / Magic Eraser / Patternful](https://go-dive.net/how-to-create-ai-art-that-jumps-off-the-screen/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4、2.6
- **#794 莫卧儿细密画 Mughal miniature：四件事一起写才不会变成泛“古代东方画”——印度-波斯宫廷题材（帝王、驯鹰人、花园、狩猎）、宝石色加金箔点缀、高地平线的扁平俯视空间与侧脸人物、繁复花卉金边；它和波斯细密画的区别是写实建模的脸和写生的动植物** — [Morphic / Director's Lookbook / ArtStyles / bluprompts / Codextroop Prompt Library](https://morphic.com/resources/images/mughal-miniature-images) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.1
- **#839 膝下画框 Knee-Down Frame：镜头贴地一寸、画面止于膝盖——只拍鞋、裤脚和地面，用“站在哪里”说人物；和低角度仰拍区分：镜头保持水平、绝不上抬去找脸，24mm 广角** — [Director's Lookbook](https://directorslookbook.app/look/knee-down-frame/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3
- **#844 构图标签速查（Illustrious/ShiitakeMix）：景别 head out of frame / feet out of frame / partially underwater shot；视角 pov hands、facing away、upside-down；透视 atmospheric perspective、vanishing point、isometric；排版 lineup、column lineup、negative space、zoom layer、projected inset；形式 cover page、card (medium)、reference sheet** — [開発室RIN (rin87.com)](https://rin87.com/sd-composition-prompt/) · 实测 · 许可标注:未标注
- **#847 低角度仰视的写法：最稳的是 from below，low angle 单独用有时几乎不变；贴地加 worm's-eye view；距离和角度是两层标签，一定要同时写 full body，否则只是“脸部特写稍微换了个角度”；人物用低机位时写明 fully clothed 并用负面排除走光** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/low-angle-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#850 双人亲吻（非性向、成人）语法：kiss 单用不决定朝向，要配 face-to-face + closed eyes + from side + 人数；种类一次只加一个（kissing cheek / forehead / hand、imminent kiss、after kiss、blowing kiss），手也只指定一个；单人“等亲”用 puckered lips + incoming kiss + pov，并在负面排除第二人** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/kiss-prompt-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.6、16.1
- **#869 相机角度 10 种（Illustrious-XL 实测）：straight-on、three-quarter view、from side、from behind、from above、from below、dutch angle、sideways（整幅旋转 90°）、upside-down、multiple views；加权并不能把俯视/仰视角度拉得更大；from behind 会自动回头，不想回头加 looking away** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/angle-guide/) · 实测 · 许可标注:未标注
- **#878 构图拆成三件事分别写：景别（画进多少：wide establishing shot, small in the frame / full-body shot, head to shoes / waist-up, bottom edge at the waistline / close-up, head and shoulders）、机位高度（eye-level / high-angle from above / low-angle from below）、视线（tilts head slightly upward, looking up）——from above 是相机，looking down 是人物** — [PixAI Blog](https://blog.pixai.art/en/ai-art-composition-beyond-prompts/) · 实测 · 许可标注:未标注
- **#930 成人双人情感场景系列模板（prompta 图库 BL/身高差/体格差约 45 页合并）：两人各写身高 cm + 动作分工（谁靠谁、谁低头看谁）+ 一个具体场所 + 机位（medium close-up from three-quarter angle）+ 场景权重词 (forehead touch:1.4) / (late night commute composition)；站内光线菜单可直接借用：blinds stripe light、subway dim、stained glass、library afternoon light、rainy street neon** — [プロンプタ (prompta.jp)](https://www.prompta.jp/prompt/bl-couple-subway-late-commute) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3、5.1
- **#980 参考图推演三式：①3×3 多机位联系表（同一时刻同一场景同一批人物，只换机位：1 正面平视 2 左前 3/4 3 右前 3/4 4 左侧 5 右侧 6 背面 7 俯拍 8 仰拍 9 荷兰角；九格等大细中性分隔线；“写的是观看位置，不要画出相机、三脚架、取景框”）②下一刻（参考图之后几秒最合理的瞬间，动作要有看得见的进展）③前一刻（让参考图成为结果）——都写明“不要缩成面朝镜头的普通肖像，也不要原样复现参考图”** — [Nomi 提示词库 (nomiaqm.com, 应用 AGPL-3.0)](https://nomiaqm.com/prompts/storyboard) · 教程/文章 · 许可标注:AGPL-3.0(仅记链接/要点)
- **#987 运镜词条“正说 + Not this 反说”写法（Director's Lookbook）：Barrel Roll（镜头绕光轴滚转，主体居中清晰，地平线房间人物一起倾倒过 40°，边缘动态模糊；≠ dutch angle 静态倾斜、≠ orbit 绕行、≠ 主体自转）/ Pursuit Arm Orbit（追拍车摇臂高速绕行运动中的车辆，低贴路面从前轮→驾驶者脸→车尾一气呵成；≠ 无人机、≠ 绕静止主体、≠ 手持）/ Match on Action（剪点落在动作中段，下一镜从新角度接同一动作同一瞬间；≠ jump cut、≠ graphic match）** — [Director's Lookbook](https://directorslookbook.app/look/barrel-roll/) · 教程/文章 · 许可标注:未标注
- **#1068 WAI-Illustrious v17 实测 20 个机位标签：full body/wide shot/cowboy shot/from side/from behind/profile/looking back/looking up 两个种子都稳；close-up、portrait、pov、foreshortening 只在一个种子生效，fisheye 远景下几乎无效；近景拍不出来时先删掉下半身服装词** — [SirenRender](https://prompts.sirenrender.com/illustrious/camera-angle-prompts/) · 实测 · 许可标注:未标注 · 次要子分类:2.1
- **#1114 机位词实测（z-image-turbo，3 种子）：俯拍和背面效果最大、低机位中等且腿显长天空变多；dutch angle 常被理解成人物身体倾斜而不是画面倾斜；straight on 几乎等于默认** — [Kawaii Prompt Lab](https://kawaiipromptlab.com/en/tips/camera-angle-comparison/) · 实测 · 许可标注:未标注
- **#1169 镜头/机位/构图速查：景别七档+机位七种+运镜七种+构图六式，每条一句例句；每个提示词最多叠 2–3 个镜头词，逐个加入测试** — [Diffusion Studio Docs（learn.diffusion.studio）](https://learn.diffusion.studio/docs/examples/camera-prompts) · 实测 · 许可标注:未标注 · 次要子分类:2.4
- **#1242 PixAI Tsubaki.2 官方提示词指南：三种公式（主体+动作+场景 / 角色召回+外观+场景+姿势动作+摄影控制+风格预设 / Tag），角色用 “character: 名字_(pixai)” 召回；Tag 不擅长描述物体间互动，关掉 Prompt Helper 用 Tag 会不稳定，互动和机位用自然语言写** — [PixAI Tsubaki.2 官方指南（pixai.art）](https://pixai.art/tsubaki-2/guide) · 实测 · 许可标注:未标注
- **#1269 难拍的机位（虫视、俯拍、POV）别只写名字：按「相机位置与镜头指向＋人物姿态与视线＋画面里看得到/看不到什么」三段写；一条提示只放一个机位＋一个景别，并写清画面下沿停在哪里** — [Dropshot AI Blog（aistudio.dropshot.io）](https://aistudio.dropshot.io/en/blog/camera-angle-prompts) · 教程/文章 · 许可标注:未标注
- **#1280 视角四要素别混用：机位角度（Kamerawinkel）、景别（Bildausschnitt）、机位位置（Kameraposition）、构图（Komposition）分开写，通常两个清楚的视角词就够，且同一提示里不要同时要俯视和仰视** — [permanio Blog（permanio.de，德语）](https://www.permanio.de/de/blog/kameraperspektiven-bildgenerierung/) · 实测 · 许可标注:未标注
- **#1296 景别按“画面下缘裁到哪里”分八级写（极远景/远景/全景/中景到膝/中近景到腰/近景到胸/特写/微距），视角另起一栏写（平视/俯视/仰视/鸟瞰/过肩/主观/倾斜），镜头语言套「景别＋视角＋构图方式＋景深控制」** — [华为云 MaaS 最佳实践（support.huaweicloud.com）](https://support.huaweicloud.com/bestpractice-maas/bestpractice_maas_0019.html) · 实测 · 许可标注:未标注
- **#1304 鞋子按“买家要看的七个角度”分镜写（外侧轮廓/前三分之四/俯视/后跟/鞋底/细节特写/一双并排），材质决定光：皮革控高光、麂皮用掠射光显绒毛、针织显纹理、漆皮控反光；一双鞋必须左右镜像** — [ORALAB 博客（oralab.ai）](https://www.oralab.ai/blog/shoe-product-photography-ai) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.2
- **#1312 荷兰角和蚂蚁视角要“写数字＋写锚点”：Dutch angle 直接给 20–35 度（只写 tilted 模型只会微微一歪），worm’s eye 必须把天空或天花板写进画面并写 camera near ground，否则会退化成普通低角度** — [AI Pro Cinematography（aiprocinematography.com）](https://www.aiprocinematography.com/video-prompt-library/ai-camera-angles/) · 教程/文章 · 许可标注:未标注
- **#1344 构图词实测：16 个常见构图词只有 6 个真正改变构图——from below/from above/from side/from behind/full body/cowboy shot 有效，同义的 low angle、high angle、worm's eye view、bird's eye view、close-up、wide shot、dutch angle 在标签型模型上几乎无效；按 Danbooru 标签名写、距离与角度各只写一个** — [AIオタクLABO（ai-otaku-labo.com）](https://ai-otaku-labo.com/stable-diffusion-composition/) · 实测 · 许可标注:未标注
- **#1360 构图像导演一样先定四个杠杆：焦距（24/35/50/85/135mm 各讲不同故事）、机位高度（仰/平/俯/顶拍/荷兰角）、景别、主体在画面中的位置；再用“前景/中景/背景”三层与对焦说明消除 AI 的扁平感；同一场景强制出五个镜头** — [FreeAcademy《The AI Image Generation Handbook》（freeacademy.ai）](https://freeacademy.ai/books/ai-image-generation-handbook/composition-and-camera-control) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4
- **#1369 用姿势参考图时要写明“参考图只用于身体姿势”，否则衣服、发型、房间也会被搬进新图；机位会跟着参考图走（俯拍的参考出俯视的人），所以要按成图想要的角度拍参考；修姿势一次只改一处并写成具体动作** — [ImageQuarry（imagequarry.com）](https://www.imagequarry.com/reference-images/pose-reference/) · 教程/文章 · 许可标注:未标注
- **#1374 Grok Imagine Image 2.0（xAI 官方提示指南）：评判标准是“画里的主体是否就是提示里的主体”，所以第一句先写主体（形态＋被什么托着＋场景）、写数量、写一次机位；按 主体→细节→美术→光→颜色→构图 固定顺序；quality 的 auto 生成时给 low、编辑给 medium，要细节就锁 medium＋2k** — [xAI Docs（docs.x.ai）](https://docs.x.ai/developers/model-capabilities/images/prompting-guide) · 实测 · 许可标注:未标注 · 次要子分类:2.4、15.1
- **#1408 机位一句要“放置相机＋点名镜头＋量出取景＋配合姿势”：只写角度名而不放相机，模型就回到平视中景；景别用“身体上的两条边”量（from the top of her head to her feet / legs out of frame），远景用“人物不到画高十分之一”；荷兰角要 20 度只回来约一半，极端设置要加码并用文字描述结果** — [ReelyArt](https://reely.art/blog/camera-angles-ai-image-prompts) · 实测 · 许可标注:未标注
- **#1421 有可数部件的服饰（鞋的鞋眼、侧面孔洞、logo 位置）光靠提示词做不对：先写一份“事实表”（每个部件在哪、相对哪个部件、各多少个）、给全角度参考图（缺正侧面时 logo 会跑到鞋舌上），数量照样写进提示但每张都要人眼数；最后剩下的字母、徽章、少一个孔要放大局部一次改一处** — [Long//Labs](https://longlabs.tech/blog/ai-shoe-images/) · 实测 · 许可标注:未标注 · 次要子分类:4.2
- **#1424 荷兰角（dutch angle）要写成“绕镜头轴滚转 N 度”而不是写 dutch/tilted 这个形容词：实测要 12° 回来两条水平线互相差 14°、要 25° 回来约 15–20°、要 40° 回来约 15° 且方向反了——度数只是提示；可用区间 10–25°，生成后用“窗台/台面两条水平线是否仍平行、人是否和房间一起倾斜”验收** — [Ottermind](https://ottermind.ai/blog/dutch-angle) · 实测 · 许可标注:未标注
- **#1428 头身比数字几乎不会被一比一执行：同图同提示只换一句实测（Seedream 5.0 Pro），写 6.5 头身量出约 6.5、写 7.5–8 头身量出约 6.3、写 9 头身量出约 6.8，腿长占比 43%/43%/45%；真正拉长腿的是机位（24mm 广角＋膝高仰拍→腿占 48%，但会切掉鞋）；头身比句只当“防大头短腿”的护栏，再用肘与腰同高等画图标尺目检** — [NoahVisualsX](https://noahvisualsx.com/en/blog/x-2114416713773261094/) · 实测 · 许可标注:未标注 · 次要子分类:2.3
- **#1440 机位与可见性冲突：一句提示里同时要“看清人脸”和“看清她面前的屏幕/手机画面”，等于让 AI 同时站在两个机位，模型只好把电脑翻过来或摆出别扭角度；先定“镜头站在哪、这个角度能看见哪一面”，要脸就写观众看到笔记本背盖，要屏幕就把机位放到人物身后稍高处；空间关系再补层级、接触点、遮挡和比例锚点** — [优设网 阿真Irene（uisdc.com）](https://www.uisdc.com/prompt-imaging-composition) · 实测 · 许可标注:未标注 · 次要子分类:2.4
- **#1453 自行车/摩托车道具最容易崩在“必须互相对上的小零件”：辐条要从居中的花鼓均匀放射、链条是连接前后齿盘的一整圈、两只踏板装在相对的曲柄上；先点名真实车型（cafe racer、bobber、chopper、菱形车架公路车），材质写成“材质＋表面处理”，用 3/4 前侧角度把传动侧藏起来，或给车轮一点运动模糊** — [Enhance AI Blog（enhanceai.art）](https://enhanceai.art/blogs/best-flux-1-prompts-for-bike-design) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.2、13.1
- **#1472 机位提示词按“主体＋视角＋景别＋要保留的细节”四段写：视角拆成“绕主体转到哪一侧”和“镜头比眼睛高还是低”两件事；中文“侧面/左侧/俯视”含义太宽，要写成“镜头在角色左手边、只看到左半边脸”；景别直接写身体部位（头和肩膀、膝盖以上、全身脚下留白）；“拉远”不等于换角度** — [3D Camera Control 博客（3d-camera-control.com）](https://3d-camera-control.com/zh/blog/ai-camera-angle-prompts) · 教程/文章 · 许可标注:未标注
- **#1516 双人对打按“蓄力—命中—结果”三格拆成三张图，每张只画一个瞬间：一人写具体动作（重心在后脚、拳越过对手防守），另一人写清楚的反应状态；强弱用信号区分（占上风者直立、呼吸平稳、低机位；吃力者微弓、喘气、高机位），机位词放句首** — [Gootaku](https://gootaku.com/blog/action-manga-choreography-guide) · 实测 · 许可标注:未标注
- **#1525 Seedream 5.0 三个版本按阶段挑：Flash 最快（1K/2K）打草稿、Pro 出定稿（1K/2K）、Lite 要 4K 时用；输出严格按设定画幅，提示开头先写“格式＋用途”并与画幅一致；没有机位控件，角度和景别写进提示前部；参考图 Pro/Flash 最多 10 张、Lite 14 张，每张写清用途** — [Cinemagiq](https://cinemagiq.com/resources/prompts/seedream-5) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4、17.3
- **#1592 景别、机位、构图三张表一起用：景别写“画到哪里”（waist up、mid-thigh up、full-body shot），机位写“镜头朝哪看”（low angle shot, camera looking up），景别要和焦段匹配（特写 85–105mm、中景 50mm、全身 35/50mm、远景 24/35mm），并把景别放在提示词最前面；角度被忽略时删掉矛盾词（portrait＋bird's-eye view）再补一个物理线索** — [Solene Prompt（soleneprompt.com）](https://soleneprompt.com/blog/angulos-planos-camara-prompts-ia) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.1
- **#1620 多人合影先排位再写词：先定人数、每人在左/中/右的固定位置、彼此距离与脸的相对大小、机位高度与裁切、身体朝向与肩线；提示词按“环境→人数→各自位置→服装姿势表情→光与机位→保留各自特征”分层写，并统一光向、焦点、色温和颗粒避免拼贴感** — [Symbol Inside（symbolinside.com）](https://symbolinside.com/how-to-create-consistent-ai-group-portraits/) · 实测 · 许可标注:未标注 · 次要子分类:6.1、16.1
- **#1640 机位高度用“具体高度＋角度数”写而不是只写名字：low angle 加“向上约30°”、high angle 加“向下约45°”、Dutch angle 加“倾斜约20°（15–30°为宜）”，并区分地面/膝部/胯部/肩部四档机位高度，景别与机位各取一个组合使用** — [Luma AI News（lumalabs.ai）](https://lumalabs.ai/news/camera-angle-prompts) · 教程/文章 · 许可标注:未标注
- **#1656 近距离过肩镜头（close over-the-shoulder）：前景肩膀占画面一侧且虚焦、远处的脸清晰，85mm、机位与眼平齐略俯 4°；别同时写 full body / wide view，并单独写清照在那张脸上的光** — [PrevizKit（previzkit.com）](https://previzkit.com/guide/close-over-the-shoulder/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.1、2.3

### 2.3 镜头焦段与景深(53)

- **#11 景深与背景虚化：depth of field / bokeh** — [LULINAworks 构图词典](https://lulinaworks.com/dictionary/composition) · 教程/文章 · 许可标注:未标注
- **#131 七种景深手法：焦点要和受光区重合** — [PixAI Blog 大師之路 Part 5（景深）](https://blog.pixai.art/zh/cinematic-lighting-depth-ai-art-zh/) · 教程/文章 · 许可标注:未标注
- **#188 焦段速查：24 / 35 / 50 / 85 / 微距 / 长焦** — [Lumenkiln AI Camera and Lens Cheat Sheet](https://lumenkiln.com/ai-camera-lens-cheat-sheet/) · 教程/文章 · 许可标注:未标注
- **#189 焦段×光圈模板：[焦段][光圈]+主体+背景+光** — [Floniks（Lens and Focal Length Guide）](https://floniks.com/learn/cinematography/lens-and-focal-length-guide) · 教程/文章 · 许可标注:未标注
- **#190 镜头词是风格暗示，不是光学计算** — [DreamDrive（Midjourney Lens and Depth of Field）](https://www.dreamdrive.ai/learn/midjourney/midjourney-lens-depth-of-field/) · 教程/文章 · 许可标注:未标注
- **#191 镜头提示词的常见错误** — [The Pixel Paradox（Camera Lens Prompt Cheatsheet）](https://thepixelparadox.com/camera-lens-prompt/) · 教程/文章 · 许可标注:未标注
- **#322 三种背景虚化写法：均匀虚化 / 渐进景深 / 三层夹心** — [で、AIはなんて？ 背景をぼかすAIプロンプト大全](https://ai-nante.com/background-blur-ai/) · 教程/文章 · 许可标注:未标注
- **#323 景深排错：blurry 只放负面；背景不虚是人物太远** — [Rinka Illust Depth of Field Prompts](https://rinkaillust.com/prompt-library/guide/lens-effect-prompts/?lang=en) · 教程/文章 · 许可标注:未标注
- **#496 美食图五个常见错：正面光、没有“主角瞬间”、过饱和、桌面材质没写、全画面都清晰** — [Morphed Nano Banana Prompts for Food Photography（常见错误）](https://morphed.app/blog/nano-banana-prompts-for-food-photography) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1
- **#499 建筑外观图像摄影师那样写：verticals kept parallel 防梯形变形，别用 tilt-shift（会变微缩），阴天光最显材质** — [Prompt Architects 30 Architectural Rendering Prompts](https://prompt-architects.com/blog/283-30-ai-prompts-for-architectural-rendering-and-visualisation) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2、2.6
- **#520 微距摄影提示：点名哪一处最清晰、选“极浅景深”或“焦点堆栈”、半透明主体用逆光、用仰视把苔藓写成森林** — [ZSky AI Macro Photography Prompts](https://zsky.ai/blog/ai-macro-photography-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#549 Risograph（孔版印刷）风：写“两种半透明专色油墨各印一次”——叠印出第三色、1–2mm 套色错位、粗网点、米色无涂层纸** — [The Cascade Hub: Risograph Duotone](https://thecascadehub.com/design/risograph-duotone/) · 教程/文章 · 许可标注:未标注
- **#551 GPT Image 1.5 官方写法：场景→主体→细节→约束的固定顺序 + 写用途；写实靠镜头与光而不是 8K；quality=low 先试** — [OpenAI Cookbook: Gpt-image-1.5 Prompting Guide](https://developers.openai.com/cookbook/examples/multimodal/image-gen-1.5-prompting_guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:18.1
- **#554 Midjourney V8.1：--no、--ow、--p 0 已移除（负面改正面描述），HD 默认；写 60–140 词连贯段落，写实用 --raw --s 100** — [Opten: Midjourney 8.1 Prompts — Structure, Mistakes, Examples](https://opten.space/en/models/midjourney-8.1) · 教程/文章 · 许可标注:未标注
- **#557 剪纸灯箱（paper-cut shadow box）：6–9 层卡纸，后层浅而透、前层近黑，暖光从后透出、窗洞发光、层间软投影** — [Director's Lookbook: Paper-cut Lightbox](https://directorslookbook.app/look/paper-cut-lightbox/) · 教程/文章 · 许可标注:未标注
- **#567 Google Imagen 官方提示指南：主体＋背景/环境＋风格三件套，先写核心再逐步加细节；“…的照片”开头与六类摄影修饰符** — [Google Cloud Vertex AI: 提示和图片属性指南](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/image/img-gen-prompt-guide?hl=zh-cn) · 教程/文章 · 许可标注:未标注
- **#572 错位透视（perspective illusion）：近大远小放在同一视线上，锁定机位、24–35mm、f/11 深景深、前后匹配光线；别写 CGI/合成** — [Imaginode: 错位透视（cinematic optical effects）](https://imaginode.ai/en/cinematic-techniques/optical-effects/forced-perspective) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.6
- **#574 变形宽银幕镜头（anamorphic）：单写 anamorphic 往往只得到宽裁切；要同时写 2.39:1、椭圆焦外、有光源的水平条纹眩光和边缘拉伸** — [ZOOOP Glossary: Anamorphic Lens](https://zooop.ai/glossary/look/anamorphic-lens) · 教程/文章 · 许可标注:未标注
- **#603 湿版火棉胶人像的“长曝光”线索：僵直坐姿与不眨眼的凝视、Petzval 镜头的旋转焦外与暗角、版边硝酸银滴痕** — [BeautifulAIPrompt / Morphic](https://www.beautifulaiprompt.com/prompts/wet-plate-collodion-tintype-blacksmith) · 教程/文章 · 许可标注:未标注
- **#604 分屈光镜（split diopter）：一个连续画面里近处和远处同时锐利、中间一条窄的虚化带，接缝藏在门框或暗边上** — [Méliès](https://melies.co/cinematic-techniques/lenses/split-diopter) · 教程/文章 · 许可标注:未标注
- **#605 镜头特性的通用写法：镜头名 + 可见的光学特征 + 一个机位动作；分屈光镜必须写“同时清晰”，否则模型只给一个焦平面** — [invideo / MoodNode](https://invideo.io/faq/how-do-you-prompt-ai-video-models-to-simulate-fisheye/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#623 Art Deco 进阶：写明年代（1920s 锯齿式 Zigzag Moderne vs 1930s 流线型 Streamline Moderne）、点名母题与地标；MJ 用 --s 500–750、宽幅 7:4、平面海报不写镜头景深** — [Geniea](https://www.geniea.com/prompts/style-art-deco) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.1
- **#654 立体模型（diorama）与移轴的区别看材质：真实建筑 + 假景深是移轴；卡纸、颜料、胶水、可见接缝 + 窄景深带才是手作模型；光要像“打在桌面上”快速衰减** — [Visual Sandbox / Chickenpie / pokanop](https://visualsandbox.com/techniques/cinema/in-camera-effects/diorama/) · 教程/文章 · 许可标注:未标注
- **#681 毛线质感靠光：用暖色侧向掠射光让每个线圈里都有细小阴影，平光会把针脚洗平成“印刷贴纸”；配微距与浅景深把背景虚掉、把玩偶读成桌上的小物** — [ImagPrompts](https://www.imagprompts.com/2026/03/blindfolded-king-portrait-exact-ai.html) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、5.7
- **#696 针孔相机（pinhole）：要写“没有镜头、全画面同样柔、没有任何清晰焦平面”、四角都压暗、长曝光让动的东西拖成虚影；否则模型会给一张背景虚化的普通照片** — [Visual Sandbox](https://visualsandbox.com/techniques/photography/camera-and-format/pinhole/) · 教程/文章 · 许可标注:未标注
- **#732 Hasselblad 中画幅数码质感：写机身 + 焦段光圈 + “HNCS 自然色、细腻影调过渡、宽动态范围”，再补可见毛孔与具体布光；点名相机的作用是给模型色彩科学和光学参照，镜头参数比机身更关键** — [Miraflow / Hasselblad Medium Format / Legnext](https://miraflow.ai/blog/how-to-make-ai-images-look-like-real-photos-prompt-tricks) · 教程/文章 · 许可标注:未标注
- **#745 棱镜摄影（prism）：把透明三棱镜贴近镜头、让一条棱边对准强点光源（太阳、路灯、无罩灯泡）才会出彩虹光带，阴天散射光做不出来；棱镜只“爬进”画面一角，主体照常曝光、光带和倒影作为引导线或幽灵般的分身** — [Adorama 42West / llplab / PetaPixel / Jake Hicks](https://www.adorama.com/alc/8-prism-photography-tips-and-ideas/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1
- **#877 Animagine XL 4.0 角度/构图标签实测 44 个，只有约一半有效：高度、距离、朝向、倾斜、景深类有效；“只有摄影师知道”的不行——50mm/standard lens 会把镜头本身画进图、telephoto 无效、rule of thirds 会画出取景框线、centered composition + symmetry 会变成左右镜像两个人、bust shot 只会换成背心；原则：写“画面里能看见的东西”** — [FreeCraftLog (freecraftlog.com)](https://freecraftlog.com/animagine-xl-angle-composition-prompt-guide/) · 实测 · 许可标注:未标注 · 次要子分类:2.4
- **#963 摆拍感 → 抓拍感三层词：①快门词（85mm f/1.8、1/125–1/160s、ISO400 轻微噪点、袖口边缘轻微动态模糊；别用 1/2000s+影棚灯，会锐成产品目录）②瞬间词用进行时（mid-step / mid-turn / caught mid-laugh / 正在回头、抬手挡光、衣摆还飘着），一组最多两个且删掉“站姿端正正对镜头”③表情写情绪进行到一半 + 只给两处小瑕疵（碎发、没理平的衣领）** — [FlowPix AI 提示词工程](https://www.flowpixai.com/prompt-engineering/aimotepaiz-ccb4f3.html) · 实测 · 许可标注:未标注 · 次要子分类:6.1、7.1
- **#972 首饰佩戴特写：戒指四件套按“先写手 → 再写戒指 → 最后写光”（手指自然放松微向掌心收、指节带真实褶皱 / 指甲修剪干净裸色甲油甲面有高光 / 细圈银戒戴在无名指指根、环口贴住皮肤 / 戒身长条柔光箱反光 + 米色绒布背景 + 浅景深，防十字星芒）；耳饰写“四分之三侧脸、耳垂完整入镜、微距焦点在耳垂”+ 金属写成色与抛光（高抛光 18k 金 / 哑光钛钢）+ 碎钻“细闪不过曝”+ 柔光箱正面补光背景压暗；永远写“耳垂上的耳饰”** — [FlowPix AI 提示词工程](https://www.flowpixai.com/prompt-engineering/jzaimtzl.html) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.1、6.5
- **#983 口播/访谈脸稳定：人脸是最难稳的——下颌变宽、眼距变、年龄来回跳；①先用描述锁脸（眼色眼距、眉形、下颌线、发型、耳钉/眼镜/痣），多段视频逐字复制同一段描述（brown → chestnut 都会变脸）②按真实访谈取景：medium close-up 读作采访、close-up 读作亲密，说话别用大特写（嘴占满画面最易漂）③85mm/50mm，广角会畸变 ④视线：直视镜头=主持人，略偏镜头外看采访者=纪录片 ⑤背景写明并虚化 ⑥柔和有来由的光：key from camera-left + gentle fill + subtle rim ⑦真要对口型用专门 lip-sync 模型** — [LzyPrompt Blog](https://lzyprompt.com/blog/ai-video-prompts-portrait-talking-head/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.1
- **#997 Seedance 2.5 导演简报栈（只有主体和动作必填，其余按上一条失败的原因依次补）：Subject → Action（一条镜头能拍住的动词链）→ Reference roles（每个 @Image/@Video/@Audio 只给一个窄任务）→ Timeline（整数秒连续区间 0-6s / 6-14s / 14-20s，无空档，是节奏预算不是逐帧剪点）→ Camera（每拍一个运镜并绑定事件）→ Continuity（不能重置的身份与状态）→ Audio（对白、音效、环境、音乐同一遍生成）→ Constraints（没有独立负面框，排除项写在提示里）** — [Versely Studio](https://www.versely.studio/blog/seedance-2-5-prompting-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.4
- **#1031 图像提示的五个旋钮：构图→镜头与焦点→光→材质→调色，每个旋钮只拧一次；空着的旋钮模型会用自己的默认值填（通常是居中、平视、随手拍）** — [SceneOS Knowledge Hub](https://sceneos.io/kb/how-to-prompt-for-images/) · 教程/文章 · 许可标注:未标注
- **#1079 镜头语言提示词顺序：景别+角度 → 主体 → 一个动作 → 具体环境与时间 → 镜头/景深 → 光源方向 → 风格放最后；景别、角度、构图都写成可量化的物理描述（“胸部以上”“相机在膝盖高度”“人物在左三分之一、朝右看”）** — [AI Film Challenge](https://aifilmchallenge.com/resources/guides/shot-language-cookbook) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4
- **#1095 极端透视（手伸向镜头）的关键是写方向“toward camera / toward the lens”而不是只写 foreshortening；手吞掉脸时加 face sharp behind the hand 固定焦平面；同一招可换成脚踩向镜头，或去掉动漫风格用于写实** — [LivePair](https://livepairai.com/prompts/foreshortening-pose-reference) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.6
- **#1152 GPT Image 2 的模型特性：LLM 读全文，可写结构化简报、行内否定与 JSON；写实用“photorealistic”一词最可靠，镜头词只当构图意图；文字放直引号＋verbatim；多参考图按序号标角色，每轮重复“保留清单”** — [Runware Docs](https://runware.ai/docs/models/openai-gpt-image-2/guides/prompting.md) · 教程/文章 · 许可标注:未标注
- **#1213 相机词按 Google 写实模板放在句尾：“photorealistic [景别] of [主体] in [场景]，光线，shot from a [机位] with a [镜头]”；一次只选一个机位和一个镜头，先定画幅，再一次只换一个变量** — [Lilach Bullock（lilachbullock.com）](https://www.lilachbullock.com/camera-angle-prompts-for-ai/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.1、2.2
- **#1318 两人身高差不丢：先给每人做正侧背三视图（同身高同头身比），再做一张“同比例身高对比图”（数字＋刻度＋头顶参考线），提示词里把身高差写成关系（A 的头顶到 B 的眉毛）并在每个镜头重复；镜头别绕圈，拆成后/侧/前分镜** — [Arub Playbook（playbook.arub.ai）](https://playbook.arub.ai/en/character-height-consistency/) · 实测 · 许可标注:未标注
- **#1379 SDXL 负面词“少即是多”对比：从网上抄来的上百词负面列表让画面变平庸——脸像粘在镜头上、五官完全对称、提示要的发丝没了、背景出现焦外虚化；起步只用 0–3 个词，按每张图的问题逐个加；能在正面提示里改的就别写进负面** — [DIFF ALICE（diffusedalice.com）](https://diffusedalice.com/articles/effective-negative-prompts) · 实测 · 许可标注:未标注 · 次要子分类:18.2
- **#1386 两人对话场面别指望一张图同时守住两张脸：按剧组的拍法拆成“主镜头＋两个反打”——主镜头只负责交代谁在左谁在右和空间，正反打每张只挂一个人的参考、另一人只露虚焦肩膀；左右朝向在主镜头定死，之后每张都核对视线方向** — [FORGR（forgr.ai）](https://forgr.ai/blog/two-character-dialogue-scene) · 教程/文章 · 许可标注:未标注
- **#1402 广角里背景路人的脸会“融化”：一张只占约 20 像素的脸是模型没有预算去画的区域，只能发明一个脸形的糊块；放大、换 4K 都救不了。三种解法按顺序试：①提示浅景深把人群写成散景；②必须看清的那一个路人，裁出来按人像尺度重画再合成回去；③换构图让人群根本不需要被看清** — [Versely（versely.studio）](https://www.versely.studio/blog/background-faces-melt-in-wide-shots) · 教程/文章 · 许可标注:未标注
- **#1404 固定种子、一次只加一句的提示词“阶梯”实测（Nano Banana 2 / GPT Image 2 / Seedream 5.0 Pro）：每词收益最大的是“光的方向＋它造成的可见后果＋要避免的默认光”这一句；镜头句只改取景和景深、收益最小；画面里会出现字的表面要么逐字指定、要么明确禁止——否则模型会自己编品牌；同一段提示换模型就是三种不同读法** — [Segmind Blog（blog.segmind.com）](https://blog.segmind.com/how-to-write-ai-image-generation-prompts-4-levers-tested-on-gpt-image-nano-banana-and-seedream/) · 实测 · 许可标注:未标注
- **#1418 两人拥抱图五步：先写“谁抱谁”（关系和年龄段）、再点名两条手臂各放哪（一只越过肩、一只环腰）、手掌平贴在有名字的布面上（大衣、后背）、写一个具体光源和一点生活杂物、让一张脸部分埋进对方肩膀——脸颊贴脸最易糊成一团，看镜头会立刻破坏“抱”的瞬间** — [GlobalGPT](https://www.glbgpt.com/features/ai-hug-generator) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1
- **#1427 AI 照片“一眼假”的 15 个原因与对应的替换词：塑料皮、无方向的平光、完美对称、坏手、乱码文字、过饱和 HDR、全画面清晰、僵硬摆拍、形容词堆叠、光与场景不符、玻璃死眼、不可能的阴影反射、千篇一律的“AI 脸”、融化的杂乱背景、无褶衣服与错误比例；先修皮肤、光向、浅景深三项，一次只改一项** — [Prompts For Photos](https://www.promptsforphotos.com/2026/10/15-mistakes-that-make-ai-photos-look-fake.html) · 教程/文章 · 许可标注:未标注 · 次要子分类:18.1
- **#1443 “AI 味”症状→该写什么→别写什么对照表：主体永远居中→写“偏右、左侧留白”而非“完美构图”；塑料皮→写毛孔、面部绒毛、鼻翼油光、不磨皮而非“皮肤细腻”；找不到光源→写唯一主光方向与软硬而非“完美光线”；假虚化→给焦段光圈焦点而非“电影感”；过饱和→写胶片介质与白平衡而非“HDR”；一切崭新→主动加瑕疵；8K/杰作/超高清是负资产** — [API易 文档（docs.apiyi.com）](https://docs.apiyi.com/api-capabilities/image-advanced-workflow) · 实测 · 许可标注:未标注 · 次要子分类:5.1
- **#1478 “湿脸/湿发”别写成情绪词：写 wet skin with water droplets 常得到一层连续油光或浮在皮肤上的大玻璃珠；改写水珠的直径（0.5–2mm）、密度、附着（被毛孔和细绒毛挂住、每颗有亮点和下方小阴影），湿发写“深色发丝顺重力斜贴在脸颊和太阳穴”；看着发干先收紧尺寸范围，看着像麻点就降密度** — [HollywoodPrompt（hollywoodprompt.com）](https://www.hollywoodprompt.com/2026/02/intense-wet-close-up-portrait-for.html) · 教程/文章 · 许可标注:未标注
- **#1488 景别构图按“景别→角度→镜头焦段→景深”四段一行写最稳；焦段要和景别匹配（脸部特写配 50–85mm，超广角配脸部特写会变形），机身型号只是质感暗示、不能代替直接写景别和光** — [juntoAI.Lab](https://juntoart.ai/lab/guide/shot-angle-lens/) · 教程/文章 · 许可标注:未标注
- **#1504 过肩镜头（OTS）先定“谁的肩膀、在哪一侧、占多宽”：写明“机位在听者左肩后方、说话者在画面右侧并朝画面左看”，前景肩头约占画幅 10–25%、虚化且不挡说话者的眼睛/嘴/手；视线对着听者隐含的眼睛而不是镜头，脸前留出视线空间** — [Aikolhub](https://aikolhub.com/over-the-shoulder-shots-cinematic-meaning-and-ai-video-prompt-formula/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4
- **#1510 雨中人像的“湿”拆成五处写：湿发松散地落在额前、脸和脖子上一颗颗真实雨珠加细微湿润高光、深色衬衫被雨浸透的布料质感、整幅画面清晰可见的一道道雨丝、虚化的暗色背景；光用柔和漫射光只在湿发/皮肤/布料上点出高光，并排除“假雨”和塑料皮** — [Huegen](https://huegen.fans/en/prompt-templates/cinematic-rain-portrait) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3、4.1
- **#1517 相机当道具要先点名“哪一类相机”：vintage film camera 和 compact mirrorless with a small prime lens 外形差很多，不写类型模型会拼出怪异的混合体、多出零件；再写背带挂在脖子上、双手自然握持（一手握机身一手托镜头），并要求机身无品牌字样** — [PromptUp](https://usepromptup.com/prompts/photo-photographer-camera-portrait/) · 教程/文章 · 许可标注:未标注
- **#1520 隔着玻璃拍特写要先给玻璃“分区”：雨珠和雨痕铺满前景当一层纵深，反光和暖色散景只放在画面四边、绝不压在对焦的那只眼睛上；只让一只眼清晰，脸的其余部分按距离自然虚化** — [Retext](https://www.retext.io/templates/scraped-through-the-glass-one-eye-in-focus) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.1、2.4
- **#1529 电影感人像的光要写成“通告单”：先镜头焦段和光圈，再点名画面里的实景光源（台灯、霓虹、壁灯、仪表盘）当“有动机的主光”并给方向角，暗侧写“负补光”，要光晕就先给薄雾和亮源，最后一句定调色** — [Postcrest](https://postcrest.com/ai-image-prompts/best-ai-prompts-for-cinematic-portraits) · 教程/文章 · 许可标注:未标注
- **#1624 “伸手抓镜头”强制透视（reachshot）：人物前倾、一只手直伸到镜头前，手因贴近镜头被夸张放大占据前景左下到中部；手刻意做成近距离虚焦、脸保持锐利，手指自然张开并要求解剖正确，4:5 竖幅** — [Omexa Prompts（prompts.omexaai.com）](https://prompts.omexaai.com/prompt/cinematic-hand-reachshot-portrait-full-prompt) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4、2.6

### 2.4 构图法则与画幅(63)

- **#81 nai5-prompting 插画构图法：先问“第一眼看什么”** — [GitHub Miint-Sunny/nai5-prompting (GPL-3.0，仅概述，不摘录)](https://github.com/Miint-Sunny/nai5-prompting) · 仓库 · 许可标注:GPL-3.0(仅概述/不摘录) · 次要子分类:15.1、16.1
- **#119 三分法构图：主体放三分线/交点并描述剩余画面** — [AutoWeeb Blog](https://autoweeb.com/blog/how-to-create-the-rule-of-thirds-for-ai-anime-composition) · 教程/文章 · 许可标注:未标注
- **#120 视线引导与留白方向（look room / lead room）** — [note（picko）構図特集#3](https://note.com/alpacako/n/n10f1dd9cf5ea) · 实测 · 许可标注:未标注
- **#121 构图标签速查：配置/透视/对称** — [りんかイラスト 構図プロンプト一覧](https://rinkaillust.com/prompt-library/type/composition/) · 教程/文章 · 许可标注:未标注
- **#122 画面裁切与镜头演出标签** — [りんかイラスト 構図プロンプト一覧（切り取り・演出）](https://rinkaillust.com/prompt-library/type/composition/) · 教程/文章 · 许可标注:未标注
- **#123 引导线的具体写法** — [Free AI Prompt Maker Blog](https://freeaipromptmaker.com/blog/2025-12-01-ai-art-composition-guide) · 教程/文章 · 许可标注:未标注
- **#132 全身不切脚：画幅比比标签更重要** — [Programming News（NovelAI 構図ガイド）](https://factoryautomation.blog/%e7%94%9f%e6%88%90ai/novelai-composition-pose-guide/) · 教程/文章 · 许可标注:未标注 · 次要子分类:17.3
- **#185 画幅比比分辨率标签更重要 + 深度分层标签** — [Promgrammer Composition & Quality Tags Guide](https://www.promgrammer.com/en/guides/composition-tags) · 教程/文章 · 许可标注:未标注 · 次要子分类:17.3
- **#186 分层空间描述：把主体、场所、天空分别标前中后景** — [CreateIO.ai Blog（10 AI Image Prompt Techniques）](https://www.createio.ai/blog/prompt-engineering-masterclass-10-techniques) · 实测 · 许可标注:未标注 · 次要子分类:1.5
- **#240 半水面构图：partially underwater shot + 上下水位控制** — [で、AIはなんて？ 半水面AIイラスト](https://ai-nante.com/partially-underwater-shot-prompt/) · 实测 · 许可标注:未标注 · 次要子分类:1.2
- **#242 水面分割构图：split level water photography** — [Kawaii Prompt Lab（水面分割ダイブ構図）](https://kawaiipromptlab.com/tips/underwater-face-submerge-test/) · 实测 · 许可标注:未标注 · 次要子分类:2.6
- **#321 前中后三层构图：subject in foreground / middle ground / layered composition** — [Mitsune SD 構図・カメラアングルプロンプト一覧](https://mitsune-ai.com/stable-diffusion-composition-camera-angle-prompts/) · 教程/文章 · 许可标注:未标注
- **#471 AI 不懂构图规则只认“构图名→典型样式”：构图名 + 英文位置词 + 意图三件套最稳** — [tomisan.com 画像生成AIプロンプトガイド【構図編】](https://tomisan.com/memorandum/22/composition-prompts2026/) · 教程/文章 · 许可标注:未标注
- **#472 七个可直接套的构图句：画框、对角线、绝对对称、三分点留视线空间、前景遮挡、前后景虚化** — [Nomi 8 composition prompts for AI image](https://nomiaqm.com/en/prompts/composition) · 教程/文章 · 许可标注:未标注
- **#473 JSON 提示里只换 camera 字段做构图对比：3/4 侧、过肩、自然框、三层纵深、对称、荷兰角** — [あいすけ 画像生成の構図比べてみたPart2（note）](https://note.com/suke_ai_code/n/nce831b4e1661) · 实测 · 许可标注:未标注 · 次要子分类:2.3
- **#474 构图标签词表：rule of odds、golden triangle、L/S/Z 字、放射、飞出画面、倒置、剪影构图** — [GAZAI 「構図」に関するプロンプト一覧](https://gazai.net/prompt-book/compositions) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#501 AI 漫画分格：先定分格再出图，大小按重要度分配，避免连续同构图，一页 4–6 格** — [AI漫画アトリエ AI漫画のコマ割りの作り方](https://aimanga-atelier.com/ai-manga-panel-layout/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.1
- **#506 水彩风分层写法：主体与留白占比、只选两三种水彩技法词，别把所有技法堆在一起** — [text2img Watercolor AI Images: Prompt Guide for 2026](https://www.text2img.pro/watercolor-ai-prompts-guide-2026/) · 教程/文章 · 许可标注:未标注
- **#508 松散水彩三原则：点名技法、点名媒介的物理痕迹、点名“克制”；白色要写“保留白纸”而不是 white** — [Promptkoi 12 Watercolor AI Prompts](https://promptkoi.com/blog/ai-watercolor-prompts/) · 实测 · 许可标注:未标注
- **#516 水中与人鱼场景的画角词：split-level view、珊瑚前景、远处小人物、朝水面的纵深、含尾巴的横长构图** — [Mitsune Stable Diffusion 水中・人魚プロンプト一覧](https://mitsune-ai.com/stable-diffusion-underwater-mermaid-prompts/) · 教程/文章 · 许可标注:未标注
- **#529 Ideogram 自定义风格：最多三张参考图，想要统一就选同调同构图的，想要意外就混搭；放一张渐变图控色** — [Ideogram Docs Style Reference](https://docs.ideogram.ai/using-ideogram/features-and-tools/reference-features/style-reference) · 教程/文章 · 许可标注:未标注
- **#531 慕夏式构图八要素：圆环与拱框做焦点、头发当构图线、植物纹把人物连到边框、4–6 色平涂石版色** — [The Prompt Index: Alphonse Mucha Visual Style](https://www.thepromptindex.com/skill/2122-illustration-style-alphonse-mucha) · 教程/文章 · 许可标注:未标注
- **#569 Gemini 图像生成官方六要素：主体、构图、动作、地点、风格、编辑指令** — [Google Blog: Gemini image generation prompting tips](https://blog.google/products-and-platforms/products/gemini/image-generation-prompting-tips/) · 教程/文章 · 许可标注:未标注
- **#576 水彩与水粉（gouache）别混：水彩写透明、湿边水渍、颜料沉积、留白纸；水粉写不透明、哑光粉感、平涂、高光是画上去的** — [Floniks: Prompting Watercolor and Gouache Styles](https://floniks.com/learn/prompting/prompt-for-watercolor-and-gouache) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.1
- **#629 韦斯·安德森式构图：正面机位、一点透视、主体正好站在中轴线上、水平线与门框对齐、不倾斜；模型跑偏就加“物理上强制对称”的成对道具（双灯、对椅、对窗）** — [Naviya Blog](https://www.naviya.chat/en/blog/wes-anderson-style-ai-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2、2.6
- **#651 极简与留白：模型天生爱填满画面，要同时写“主体在哪、占多大”和“空的地方是什么表面”；vast / expanse of 放在背景词前能让模型分给背景更多面积** — [Floniks](https://floniks.com/learn/prompting/minimalism-and-negative-space-prompts) · 教程/文章 · 许可标注:未标注
- **#657 ComfyUI IPAdapter（cubiq，GPL-3.0）风格与构图迁移：风格串到构图时改用 Precise Style Transfer，SDXL 先试 style_boost 2；构图迁移 SDXL 强度 0.8、boost 0.3，SD1.5 强度 0.6、boost 0.35** — [cubiq/ComfyUI_IPAdapter_plus (GPL-3.0) / comfy.icu](https://github.com/cubiq/ComfyUI_IPAdapter_plus) · 教程/文章 · 许可标注:GPL-3.0(仅概述/不摘录)
- **#663 旅行海报先设计地标再加质感：一个地标、一条视觉路线、三个大形状，缩略图能认出来再给五色墨分配“职责”，纸纹与套色错位最后加** — [FreeArtGen Blog](https://www.freeartgen.com/blog/vintage-travel-poster-prompts) · 教程/文章 · 许可标注:未标注
- **#664 黄金比例与斐波那契螺旋：不要画螺旋线，而是翻译成空间语言——主体放在螺旋“眼”、地平线在黄金分割处、河流道路沿弧线从一角卷向焦点，对侧留负空间** — [Floniks](https://floniks.com/learn/cinematography/golden-ratio-and-classic-composition) · 教程/文章 · 许可标注:未标注
- **#686 电影接景画（matte painting）：远景分成好几层雾，每往后一层更淡更蓝、对比更低；细节只放在前景和视线落点，人物只是一粒，让大气感来撑起规模** — [Director's Lookbook](https://directorslookbook.app/look/atmospheric-matte-painting/) · 实测 · 许可标注:未标注
- **#687 让环境“真的巨大”：只写 colossal/vast 只会得到“挺大”的东西，必须放一个大家都知道尺寸的参照物（一个小人、一辆车、一扇门），再分别写清前、中、后三个纵深带里各有什么** — [Scult Tools](https://tools.scult.in/prompts/midjourney/midjourney-fantasy-scifi-environment-matte-painting) · 教程/文章 · 许可标注:未标注
- **#698 蚀刻版画（etching）要和麻胶、丝网、炭笔、激光雕刻分开：写“酸蚀出的细线 + 有意的交叉排线 + 克制的版色（plate tone）+ 纸的齿纹”，并给一张“线图”说明哪里最暗、哪里留白** — [PromptAtlas](https://promptatlas.co/prompts/etching-art-prompt) · 教程/文章 · 许可标注:未标注
- **#737 极光（aurora borealis）写实：颜色按高度分层——下部电光绿、上缘紫、强暴时最高处才有红，绝不出现黄橙；点名形态（帘幕/弧/冕状）、写极光把雪地和水面染绿，并放一个暗而有细节的前景（暖窗木屋、松林、冰湖）** — [ZSky AI / aurora.is](https://zsky.ai/blog/ai-aurora-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3、5.1
- **#764 风格派 / 新造型主义（De Stijl, 1917）：只有黑色横竖粗线、白底和少量纯红黄蓝色块，矩形必须明显大小不等、白色占多数；不要斜线和曲线，海报文字要放进网格里自己的矩形，否则会变成“蒙德里安画 + 打字标题”** — [Visual Sandbox / Director's Lookbook / ArtMovements / media.io / Filmora](https://visualsandbox.com/techniques/print/design-movements/de-stijl/) · 教程/文章 · 许可标注:未标注
- **#778 达达照片蒙太奇拼贴（Dada photomontage）：要“剪”不要“融”——每块碎片保留白色纸边和轻微投影、故意错乱比例（小身体大头、比楼还大的手）、随机角度、勒索信式混排字、新闻灰加黑加一点红；先定一个核心矛盾，避免整齐网格和平滑合成** — [Visual Sandbox / Director's Lookbook / LetzAI Atlas / PromptAtlas](https://visualsandbox.com/techniques/print/art-movements/dada-collage/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#784 印度马杜巴尼画（Madhubani / Mithila painting）：粗黑双线勾形、线内填细密平行排线和点、每个空隙都塞满鱼、孔雀、莲花和花草，平涂天然色（朱红、姜黄、靛蓝、叶绿、黑）在手工纸上，加几何或花卉边框；不要写成泛印度纹样或曼陀罗，也别照搬神像与仪式构图** — [Director's Lookbook / AI Image Prompt Ideas / Midlibrary / PromptAtlas](https://directorslookbook.app/look/madhubani-painting/) · 实测 · 许可标注:未标注
- **#802 中国木版年画（杨柳青、桃花坞）：三条必须写——传统五色平涂不渐变、构图塞满不留白（horror vacui）、粗黑均匀的木版轮廓线；再加产地名、木版套色的轻微错版和宣纸纹理，并用 Chinese 而不是 Oriental，否则会画成干净白底的水彩插画或东方主义画** — [FlowPix / DogPrompt / 共绩算力 / 数字侨民](https://www.flowpixai.com/ai-art/ai-folk-culture-painting.html) · 教程/文章 · 许可标注:未标注
- **#831 日本友禅染 Yuzen / Kyo-Yuzen：它是“像在着色本上画画”的糊防染——用米糊 itome nori 挤出极细白线锁住轮廓，再一色一色刷进区块并做ぼかし渐变；要写细白防染线、绘具画感、留白与金箔/刺绣点缀，别写成扎染或印花重复纹** — [Kogei Japonica / Gallery Japan / Kyoto National Museum / Kyoyuzen](https://en.kogei-japonica.com/media/skills/kyo-yuzen/) · 教程/文章 · 许可标注:未标注
- **#849 16:9 改 9:16 竖版的扩图指令：不能只说“变竖”，要同时写 reframe/extend + keep unchanged——只向上下延伸背景、不缩小主体、不裁切、不新增人物物件、保持原透视与氛围；ChatGPT/Gemini 用自然句，Midjourney/SD 用参考图 + --ar 9:16 重新生成** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/image-aspect-ratio-916-prompt-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.6
- **#852 Midjourney --sref 风格码：同一提示套 30 个 SREF 的对照——SREF 是一个数字，带走调色、媒介、笔触；提示保留主体、构图与内容；Niji 下同码效果会变；用 Midlibrary 查码再小量试** — [Midlibrary](https://midlibrary.io/midguide/midjourney-sref-1-prompt-30-styles) · 教程/文章 · 许可标注:未标注
- **#865 对称构图三类：镜像对称（水面倒影，分割线放正中、少数该把地平线居中的场合）、放射对称（从中心点辐射：螺旋楼梯俯拍、车轮、花瓣）、图案重复（成排窗、拱、柱）；对齐要精确，再在稳定画面里故意放一个打破对称的元素** — [iPhotography](https://www.iphotography.com/blog/symmetry-in-photography-composition) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2、2.5
- **#938 分辨率与放大：SDXL 系只用训练桶 1024×1024 / 1152×896 / 1216×832 / 1344×768（及竖版），非桶比例易变形或出重复主体；Flux 每边 768–1408 内；Hi-Res Fix 两段：原生 1024 出构图 → 放大 1.5–2×（Latent 或 4x-UltraSharp / RealESRGAN）→ 二次去噪 0.4–0.55；SUPIR 用 SDXL 做 Q/F 两阶段修复放大** — [aiofm.info](https://aiofm.info/en/guides/ai-aspect-ratio-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:17.2、17.3
- **#1011 按“最终用途”构图：笔记本壁纸——先按屏幕比例生成（MacBook≈16:10、多数 Windows 16:9/16:10、Surface 3:2，系统会裁切填满）、顶部一带留空（菜单栏+刘海）、主体避开图标列（macOS 图标在右、Windows 在左）、小屏上两种色温对比（暖灯 vs 冷夜、桃色→薰衣草渐变）比细节更耐看；品牌吉祥物——先为最小尺寸设计（40px 圆形头像：大眼、简单剪影、2–3 色）、给一个说明业务的道具、写一句永不改的角色描述只换姿势表情** — [PromptKoi Blog](https://promptkoi.com/blog/ai-laptop-wallpaper-prompts/) · 实测 · 许可标注:未标注
- **#1014 缩略图/封面构图简报：一个焦点、高对比、≤4 个词的文字、右下角（时间戳位置）不放重要内容；三个方案要构图不同而非换色；每个方案写前/中/背景与视线首落点、主体表情姿势、文字原文与位置、配色对比、要避免的；以“120px 宽仍能看懂___”做测试** — [The Prompt Index](https://www.thepromptindex.com/prompt/2405-thumbnail-concept-briefs-you-can-design-or-hand-off) · 实测 · 许可标注:未标注 · 次要子分类:5.7、7.1
- **#1025 框中框（frame within a frame）结构化写法：场所→机位高度/距离→前景框材料→主体位置→浅景深（框虚主体实）→色温→动作→比例** — [15ml（nrlayerstudio.com）](https://nrlayerstudio.com/ai-composition-prompt-guide/) · 实测 · 许可标注:未标注
- **#1030 把三分法翻译成具体位置：主体在哪一条三分线、朝向那一侧留空、引导线写清“从哪开始到哪结束”、留白要写成有质地和面积的“东西”；模型又居中就把位置句挪到最前** — [Visual AI Club](https://visualaiclub.com/guides/composition-for-ai-images) · 教程/文章 · 许可标注:未标注
- **#1033 环境概念图“定场镜头”模板：超宽画幅、下三分之一放一个很小的比例尺人物、主体建筑占中景、远景靠空气透视淡出，再配单一光向和一处强调色** — [God of Prompt](https://godofprompt.ai/prompt-library/environment-concept-art-establishing-shot) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.1
- **#1127 机位与构图的书写顺序：机位→镜头焦段→构图规则→光→风格，先把空间定死再加细节；只用一个机位词，前中后三层景深＋前景遮挡框住主体，系列图固定焦段/距离/机位保持人物比例** — [GensGPT Blog](https://www.gensgpt.com/blog/camera-angles-composition-ai-image-generation-2026-guide) · 教程/文章 · 许可标注:未标注
- **#1148 “先写镜头再写主体”：景别→焦段→机位→运动感→光的固定顺序，只加一条构图规则（前中后景分层 / 引导线 / 有意图的留白），低机位、俯拍、荷兰角各对应一种情绪** — [Nat Currier (nat.io)](https://nat.io/blog/ai-camera-composition-guide) · 教程/文章 · 许可标注:未标注
- **#1183 构图五件套按“摄影师给团队的拍摄说明”来写：三分线+视线朝空白、引导线指向主体、前中后三层各写内容与虚实、框中框、负空间写占比** — [Cliptics Blog（cliptics.ai）](https://cliptics.ai/blog/pro-level-ai-prompts-lighting-composition-camera-language-2026/) · 教程/文章 · 许可标注:未标注
- **#1197 主体位置要写成“哪一侧三分之一+其余画面是什么”：rule of thirds 只是弱提示；留白必须写成一个具体平面（素墙、天空、静水、雾），否则会被填满；先定画幅再写构图** — [IMAGEKA Guides（imageka.com）](https://imageka.com/pages/guide-color-composition.php) · 教程/文章 · 许可标注:未标注
- **#1249 构图词哪些可靠哪些不可靠：centred、rule of thirds、negative space、symmetrical、close/tight/wide framing 可靠，“杯子在左、书在右”这类精确摆位只是碰运气；画幅比例是“强制”而非“请求”，先改比例再加构图词；要留字位就写“空”，别写“留标题位”** — [AI Tutorials（aitutorials.co.uk）](https://www.aitutorials.co.uk/prompting/image-prompt-tips/controlling-composition-and-framing/) · 教程/文章 · 许可标注:未标注
- **#1262 改提示词的收敛循环：先随机种子出 4–8 张，挑“构图最接近”的那张（不是最好看的）锁种子，每次只改一处再生成，差异就是这处改动的效果；收尾时解锁种子再跑 4 张，都在目标附近才算提示词写对了，否则只是调到了一个好种子** — [Promptfy AI Blog（promptfyai.com）](https://promptfyai.com/blog/seeds-and-iterating-without-starting-over) · 实测 · 许可标注:未标注
- **#1328 留白要“当成一个物体来描述”而不是写 empty background：写清空白是什么表面、占画面多少、质感多平，并和主体位置写在同一句；对称与三分法二选一，主体要“小”才离得开中心** — [Genlaxy Blog（genlaxy.ai）](https://genlaxy.ai/blog/negative-space-and-composition-words-for-ai-images) · 教程/文章 · 许可标注:未标注
- **#1376 人像构图把“位置＋留白＋景别＋机位”写成一句：不写构图模型默认居中、背景平衡；三分法写“主体对齐左三分线、右侧留白”，人像主体至少占画面一半，裁切避开脖子/手腕/膝/脚踝等关节（写 mid-thigh、mid-torso），机位只偏 5 度就能改变情绪** — [AIPortraitPrompts（aiportraitprompts.com）](https://www.aiportraitprompts.com/blog/ai-portrait-composition-guide/) · 教程/文章 · 许可标注:未标注
- **#1392 画幅比例是构图指令而不是导出设置：同一提示换 9:16 和 16:9，模型会“重新构图”而不是裁切——竖幅堆纵深、主体从膝到头顶占满，横幅横向铺开加环境和侧光；所以每个比例原生生成并换一句对应的取景语，竖版平台给 UI 留顶 12%、底 20% 的禁区** — [Cypriot（cypriot.ai）](https://cypriot.ai/blog/one-frame-every-platform-aspect-ratios-for-ai-creative) · 实测 · 许可标注:未标注
- **#1403 “主角道具”才做道具设定图：会被拿、被传递、承担笑点或推动转场的道具单独出一张 2–3 视图的道具板（浅灰无缝背景、同一比例同一地平线、正/背/三分之四），设计只写一次——材质、颜色、相对手的尺寸、标记、磨损、以及“它没有什么”；背景道具交给场景板，随身道具放进角色设定图** — [Yasser Ashour · The Master Guide（yasserashour.com）](https://www.yasserashour.com/directors-notes/master-guide/visual-anchors/prop-sheets-and-detail-locks) · 教程/文章 · 许可标注:未标注 · 次要子分类:13.1
- **#1456 风景/大场面没有纵深时，把画面拆成“前景框—中景路—背景淡”三个分句按从近到远的顺序写：前景要暗、近、略虚、被画框切掉一部分；中景放主体和 S 形引导线并写明终点；背景每一层比前一层更淡更蓝、低对比，只留大形** — [Airogenia（airogenia.com）](https://airogenia.com/ja/blog/foreground-midground-background-depth-layers-in-ai-landscapes) · 实测 · 许可标注:未标注
- **#1493 Midjourney 版本差异速查（2026-11）：默认已是 V8.2（偏审美与个性化、新 Edit Model 取代 Omni/Character Reference 与 Retexture）；V8.1 快 4–5 倍、可开 HD 2K（--hd，比例上限 4:1）、Raw 提高遵循度；V8 系不支持 --q、种子约 99% 可复现；Niji 7 更字面化、线条更干净平面** — [Midjourney Docs](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version) · 实测 · 许可标注:未标注
- **#1502 Google Cloud 官方 Nano Banana 提示指南：先用一个“强动词”说明要做什么操作；纯文生图用 主体＋动作＋地点/背景＋构图＋风格 的叙述句，带参考图用 参考图＋关系说明＋新场景，联网用 检索请求＋分析任务＋视觉转换；编辑时写清哪些保持不变；用正面描述代替“不要”** — [Google Cloud Blog](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) · 实测 · 许可标注:未标注 · 次要子分类:8.3、15.1
- **#1528 构图按“四根支柱”逐项写而不是只列物体：位置（主体放左/右三分之一并朝向留白一侧）、视角（机位高度＋焦段＋距离）、纵深（前景/中景/背景分三句各写一样东西，远处更淡更蓝）、视线流（引导线或框景从某个角落指向主体）** — [Praxis Library](https://praxislibrary.com/learn/modality/image/composition-prompting.html) · 教程/文章 · 许可标注:未标注
- **#1544 手机壁纸（9:16）构图按“三条带”分区：顶部留给时钟和小组件、底部留给图标和 Dock、主体只放中间带；生成前先定比例，写明“calm, minimal composition, smartphone wallpaper”，时钟背后要暗或纯净以保证可读** — [Lovino](https://lovino.ai/blog/ai-phone-wallpaper-generator) · 实测 · 许可标注:未标注
- **#1560 景别和机位要一起明写：不写时模型默认“居中的中景＋平视”；先定景别（大远景/全景/中景/近景/大特写/过肩/双人镜头）再定高度（平视/低机位/高机位/顶拍/荷兰角/主观视角），再配三分法、负空间或引导线与画幅比例** — [PromptSeen](https://www.promptseen.io/blog/how-to-write-cinematic-ai-image-prompts-tips-examples-and-key-terms/) · 教程/文章 · 许可标注:未标注

### 2.5 镜中与反射(7)

- **#196 映り込み三式：瞳中风景 / 水面镜像 / 窗玻璃人脸** — [で、AIはなんて？ 瞳・水面・ガラスへの映り込みプロンプト](https://ai-nante.com/reflection-prompts-ai/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.4
- **#197 映り込み通用词与反射面清单** — [で、AIはなんて？ 瞳・水面・ガラスへの映り込みプロンプト（共通タグ）](https://ai-nante.com/reflection-prompts-ai/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.4
- **#265 镜中怪异构图：能做到与做不到的** — [Kawaii Prompt Lab（18 Mirror & Reflection Horror Setups）](https://kawaiipromptlab.com/en/tips/mirror-reflection-horror-test/) · 实测 · 许可标注:未标注
- **#712 Y2K 千禧铬金属：铬字要写“镜面反射里有一条地平线（上亮下暗）”，否则只得到平灰金属色；再加半透明玻璃蓝面板、星芒镜头光和全局柔和外发光** — [Visual Sandbox](https://visualsandbox.com/techniques/print/screen-and-digital/y2k-chrome/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3、8.1
- **#882 慵懒/物憂げ ennui 姿势：让观者想“她在想什么、在等谁”——低垂上身、脸颊贴手托在镜面桌上，视线顺着反光面往下飘、眉放松、不笑；机位贴近桌面高度的 3/4 正面，下半画面收倒影；暗室单侧左上柔光、另一侧落入阴影** — [で、AIはなんて？ (ai-nante.com)](https://ai-nante.com/ennui-pose-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:7.2、7.3
- **#1272 液体飞溅/运动模糊别混写：一条提示只描述一个物理事件——液体从哪来、沿什么路径飞、选“高速快门定格水滴”还是“长曝光流动”二选一，再写液体与物体、地面的接触（湿亮、积水、倒影、投影）和透明折射** — [Nightjar Help Desk（nightjar.so）](https://nightjar.so/help-desk/how-do-i-get-realistic-motion-blur-or-splash-effects-for-my-product-photos-in-ai-images) · 教程/文章 · 许可标注:未标注
- **#1654 湿润表面：写“水膜＋大小不一的水珠与水痕＋高光碎成许多小反射点＋镜面倒影方向与实物一致”，避免把水写成一层油、倒影糊成一片，或所有水珠一样大像贴图** — [24frames 二十四格（24frames.art）](https://24frames.art/en/term/tex-wet) · 实测 · 许可标注:未标注

### 2.6 透视与特殊视图(8)

- **#47 foreshortening 透视缩短 vs depth of field** — [Danbooru Wiki (社区维基，无明确开源许可，仅摘要+短标签)](https://danbooru.donmai.us/wiki_pages/foreshortening) · 社区维基 · 许可标注:无明确许可(仅摘要/链接)
- **#50 NovelAI 文档：多视图与角色设定页** — [NovelAI Docs (官方文档，版权保留，仅摘要+短标签)](https://docs.novelai.net/en/image/tutorial-charactercreation/) · 官方文档 · 许可标注:官方文档版权保留(仅摘要)
- **#235 鱼眼透视实测：fisheye + perspective + foreshortening** — [note mono. works（Anima 鱼眼透视提示词 30 张验证）](https://note.com/tasty_cougar8018/n/n8264b41bc5fa?hl=en) · 实测 · 许可标注:未标注
- **#475 空间纵深五技巧与开放/封闭空间词：空气透视、大小对比、重叠、线性透视、色彩透视（MIT）** — [SOLO-Skill image-prompt-reverse composition.md（MIT）](https://github.com/SOLO-PW/SOLO-Skill/blob/main/image-prompt-reverse/references/composition.md) · 实测 · 许可标注:MIT · 次要子分类:2.4、5.7
- **#487 等角（isometric）透视锁定：只写 isometric 不够，要写机位锁定 + 浮空底座 + 同一网格** — [Promptkoi 20+ Isometric AI Prompts for Tiny Worlds](https://promptkoi.com/blog/isometric-ai-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#488 等角图骨架：投影词放最前、叠加 no perspective / orthographic / 30 degree，主体要紧凑** — [artpromptsgenerator.org Isometric AI Art Prompts](https://artpromptsgenerator.org/isometric-ai-art-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#709 拜占庭圣像（Byzantine icon）：蛋彩画在木板上、抛光金箔底、正面静止人物与扁平光环、程式化的衣褶高光线和反向透视；不是彩色玻璃也不是文艺复兴写实** — [Director's Lookbook](https://directorslookbook.app/look/byzantine-icon/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、8.1
- **#752 中世纪泥金装饰手抄本（illuminated manuscript）：金箔是必写项——没有 gold leaf 就只是“中世纪插画”；再写陈年犊皮纸、历史化首字母、藤蔓边框与页边怪兽、矿物颜料名和扁平透视，只写 medieval painting 会跑成文艺复兴油画** — [ArtStyles / pokanop AI Prompts / Morphic](https://artstyles.com/guides/how-to-draw-illuminated-manuscript-art-style) · 教程/文章 · 许可标注:未标注

## 4 服装专项(70 条)


### 4.1 日常服饰与款式词典(38)

- **#72 n714 服装词库（上装/外套/和风/职业）** — [GitHub n714/stable-diffusion-prompt-library-zh_CN (MIT)](https://github.com/n714/stable-diffusion-prompt-library-zh_CN) · 仓库 · 许可标注:MIT
- **#159 和服构文：[着物名],[带名],[装饰/材质],[纹样/氛围]** — [で、AIはなんて？ 和服プロンプトまとめ](https://ai-nante.com/kimono-prompts/) · 教程/文章 · 许可标注:未标注
- **#160 连衣裙/和服类型词典** — [UruruAILab 服装プロンプト一覧](https://ururuailab.com/sd-prompt-clothes/) · 教程/文章 · 许可标注:未标注
- **#294 万圣节装扮 11 种：halloween costume 作底才像“扮装”** — [AI見本帳 『ハロウィン仮装』のプロンプト見本](https://ai-mihon.com/article/20261004-c07dd3f2) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.4
- **#366 女仆装：基础词 + 颜色/裙长/装饰，负面加 multiple outfits** — [Mania AI メイド服プロンプトまとめ](https://mania.romptn.com/article/stable-diffusion/3347/) · 教程/文章 · 许可标注:未标注
- **#367 女仆装款式词：古典/哥特/咖啡馆/蒸汽朋克/战斗/军装** — [で、AIはなんて？ メイド服プロンプト28選](https://ai-nante.com/maid-prompt-list/) · 教程/文章 · 许可标注:未标注
- **#406 袜子按长度分档：ankle → quarter → crew → knee-high → over-the-knee → thigh-high** — [UruruAILab 靴下プロンプト一覧](https://ururuailab.com/sd-prompt-socks-shoes/) · 实测 · 许可标注:未标注
- **#408 鞋子基础词与 LoRA 线索：模型不认的袜/鞋款式再挂 LoRA** — [レベルマ 靴下・靴のプロンプトまとめ（note）](https://note.com/levelma/n/n5fdb484507ea) · 教程/文章 · 许可标注:未标注
- **#430 Illustrious 系铠甲实测：knight 单写几乎无效、plate armor 会出盘子、samurai 不出甲胄** — [悠～ゆう～【Illustrious】服装のプロンプト（ファンタジー①）](https://note.com/yukyu_haruka/n/n7debef7edc28) · 实测 · 许可标注:未标注
- **#431 旗袍同义词实测：china dress / qipao / cheongsam 出图无差，qipao 最省 token** — [Kawaii Prompt Lab チャイナドレス検証 china dress vs qipao vs cheongsam](https://kawaiipromptlab.com/tips/china-dress-test/) · 实测 · 许可标注:未标注
- **#456 浴衣衣襟要右前（从观者看呈小写 y），左右翻转后几乎必错** — [PixAI 夏祭り・浴衣（衿の合わせ）](https://blog.pixai.art/ja/summer-anime-prompt-august-scenes-ja/) · 教程/文章 · 许可标注:未标注
- **#853 ComfyUI/SD 提示词总表 717 条的分类框架：角色类型 30、表情 150、发型 115、服装 173、姿势 30、背景 119、相机角度 50、灯光 50；表情/发型/背景都以“同角色同设定 3 个种子”逐个测试并标 ◎○△× 效果——先查效果再拼提示** — [FreeCraftLog (freecraftlog.com)](https://freecraftlog.com/comfyui-prompt-roundup-summary/) · 实测 · 许可标注:未标注 · 次要子分类:7.1、7.2
- **#905 和服标签总表：kimono / furisode / yukata / bath yukata、short / sleeveless / frilled kimono、花纹 floral print / cherry blossom print / maple leaf print / striped / checkered kimono；礼装 uchikake、layered kimono（十二单）、kariginu、hagoromo；hakama / red hakama / hakama pants；外衣 haori + haori himo、happi、hanten；miko / nontraditional miko、wa maid、kappougi；配件 obi / obijime / tasuki / kanzashi / tsumami kanzashi / fox mask / uchiwa / folding fan / oil-paper umbrella / geta / zouri / tabi** — [開発室RIN (rin87.com)](https://rin87.com/sd-kimono-prompt/) · 教程/文章 · 许可标注:未标注
- **#922 女仆装分型：victorian maid（long black dress + cream apron，长裙古典）/ 粉蓝等 pastel 短款 / navy·brown 实用款；道具 holding a tea tray、feather duster、holding a broom；场景 mansion parlor、dining room、mansion library、sunlit hallway；男款 butler：tailcoat + necktie** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/maid-outfit-prompt-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:13.1
- **#927 圣诞主题词库：服装 santa costume, long red coat, reindeer antlers headband, winter coat + scarf；场景 christmas market, christmas lights / string lights, wreath, christmas tree, ornaments；小物 gift box, christmas cake, gingerbread, candle on a table；贺卡用 no person, a single snowman, storybook colors, copy space** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/christmas-prompt-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3、1.4
- **#928 日常服装单品英文全表（偏成人/男女通用）：衬衫 dress shirt / oxford / flannel / henley / polo；针织 crewneck / v-neck sweater / knit vest / pullover / sweatshirt；外套 overshirt / shirt jacket / overcoat / wool coat；下装 pleated long skirt / wide-leg pants / trousers；鞋 loafers；串色时用 BREAK 分上下装** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/clothing-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#965 试穿/换装指令的动词决定衣物与身体的覆盖关系：穿上=贴合包裹（两臂进袖、衣襟合拢）、换上=先退后上（补“身上只穿这一件”防叠穿）、搭配上=只管同框（必须跟位置词）、试戴=接触不包裹（耳环挂、项链贴、手表扣、戒指套）；冷门：披上=盖肩不进袖、系上=必须出结或扣、蹬上=鞋；歧义时模型回落到品类先验（外套→拿着/披着，围巾→搭手臂，手表→悬在腕上）** — [FlowPix AI 提示词工程](https://www.flowpixai.com/prompt-engineering/zhilingVL-c2e9d5.html) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.6
- **#985 潮流风格全身穿搭的分块提示结构（GPT Image 2.5 作例）：[Hair and head accessories] / [Outerwear] / [Top] / [Bottom] / [Legwear and footwear] / [Accessories] 各写一段完整句，每件写材质 + 版型 + 五金细节 + 虚构品牌字样；风格库：McBling（2000 年代热粉、水钻、超低腰喇叭裤、天鹅绒、厚底）、Coastal Cowgirl（弯檐牛仔帽、浅蓝条纹衬衫、绿松石、流苏）、Fairy Grunge、Dopamine Dressing（高饱和撞色）、ワンホン（中国网红华丽风）、キョンシー（立领盘扣、红流苏、符纸）、ニーソ／黒タイツ全身搭配** — [で、AIはなんて？ (ai-nante.com)](https://ai-nante.com/mcbling-fashion-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.6
- **#992 服装花纹 Danbooru 标签：条纹系（vertical stripes、double vertical stripe、pinstripe pattern、multicolored / colored stripes、tiger stripes）、格纹系（argyle、gingham、plaid、houndstooth 千鸟格、grid print）、印花（polka dot、paisley、fleur-de-lis、cross print、camouflage、animal print / leopard / cow / snake / shark / bat / bear / bird print、paw print、food print）、和柄（asa no ha (pattern) 麻叶、egasumi 云霞、kojitsunagi (pattern)、sakuramon 樱纹）、patterned clothing / patterned background** — [aiaicreate](https://aiaicreate.com/sd-prompt-clothing-pattern/) · 教程/文章 · 许可标注:未标注
- **#996 服装 Danbooru 标签 173 种 × 3 种子实测（Illustrious 系，2026-10）：女性 168 种 163 个三种子全中、无一失效，服装标签和发型标签一样“听话”；真正的坑是连带变化——①改上衣时下装被改（加吊带、变高腰或膝上丈）→ 下装也写丈与形 ②未指定颜色的衣物会变色（jeans 把白衬衫变灰）→ 每件写颜色，4 件以内不串色 ③不写衣服模型会给暴露度高的衣服 → 不改的部位也写素色衣物 ④blazer / sweater vest / plaid skirt 带徽章时偏向学生制服 → 负面加 uniform, emblem ⑤leather jacket 的“皮”会扩散到裙裤 → 写明下装材质 ⑥layered clothes 单写难出叠穿，直接写要叠的衣物名；内外顺序怎么写都不会颠倒** — [freecraftlog (クーラット)](https://freecraftlog.com/comfyui-character-outfit-variations-complete-guide/) · 实测 · 许可标注:未标注
- **#1054 和服种类只选一个主标签：kimono / yukata / furisode / hakama / haori 二选一，furisode 与 yukata 同时加重会让袖长变成中间值；按“种类 → obi → 花纹 → 履物”顺序补；浴衣配 geta、礼装配 zouri + tabi；白无垢先只写 white wedding kimono + wataboshi** — [プロンプタ（prompta.jp）](https://www.prompta.jp/guides/kimono-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#1087 服装写成“可组装的结构”而不是风格词：衣型与长度、领型与袖型、层次与搭叠、闭合方式、材质印象、鞋、颜色落在哪件上；再挑一件“标志物”并写清具体位置，用“Avoid …”排除会改变轮廓的单品** — [MkAnime](https://mkanime.ai/guides/anime-character-prompt-template) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.2、15.1
- **#1134 服装面料“物理链”与跨模型通用写法：纤维→织法/针织→表面光泽→垂坠行为→一个工艺细节；无负面框的模型改写成正向排除和“保留清单”，整段控制在 80–150 词** — [Vantaige Blog](https://vantaige.io/blog/ai-fashion-prompts-consistent-2026) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.2、15.1
- **#1194 Illustrious（WAI v17）24 个服装词同种子实测：24/24 都能出；不写颜色时 9 个会偏米色/奶油/棕；部分词自带附加物（raincoat 让街道变湿、hanfu 带发髻发簪、wedding dress 带头纱、denim jacket 带牛仔裤）** — [SirenRender Prompt Library（prompts.sirenrender.com）](https://prompts.sirenrender.com/illustrious/clothing-prompts/) · 实测 · 许可标注:未标注
- **#1235 服装商品图六层公式：单品身份与设计点（double-breasted blazer with peak lapels）→面料与手感（navy wool crepe、heavy indigo denim slightly broken-in）→版型与结构（wide-leg、sharp pleats、oversized boxy）→与单品匹配的场景→光线→相机与成片风格** — [MockIt AI Blog（mockit.ai）](https://mockit.ai/blog/ai-prompt-fashion-clothing/) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.2、5.1
- **#1256 职业制服/角色服：先试“制服名”，不对再按「颜色＋上衣＋下装＋领口小物＋鞋＋排除项」拆写；CA 写 navy tailored jacket＋silk neck scarf＋bare head without any hat，护士写 lavender scrub top＋white trousers＋no cap，女仆写长黑连衣裙＋白领＋白荷叶边围裙；固定全身构图和灰色影棚作对照底** — [イカムフォート・プロンプト（ikam-faut.com）](https://ikam-faut.com/posts/00064/) · 教程/文章 · 许可标注:未标注
- **#1289 服装素材按「色＋素材＋服种」写，素材不出效果时用一句话补“该素材特有的表面状态”（silk＝smooth surface, subtle natural sheen；velvet＝soft pile, deep sheen；linen＝visible fibers, subtle wrinkles），再加侧光强调布纹** — [テレンパレン（terenparen.com，日语）](https://terenparen.com/archives/753) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.2、4.3
- **#1310 “手放哪”的答案是给手一个道具任务：真的在用（啜饮、读书、扶帽、把太阳镜推到头顶、外套搭肩捏领口），而不是僵硬地拿在身侧；道具一次一件最多两件，别挡在镜头和脸之间** — [PoseOverlay 博客（poseoverlay.com）](https://poseoverlay.com/blog/posing-with-props) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.4、13.1
- **#1326 西装要写成“一串决定”：布料→肩线→翻领形状与宽度→扣位→裤脚落差，每项只选一个并在整组提示里逐字复用；条纹会弯、双排扣数量会漂，要拉远或单独核对** — [Femimg 博客（femimg.com）](https://femimg.com/blog/tailoring-and-suiting-editorial-with-ai) · 教程/文章 · 许可标注:未标注
- **#1373 叠穿（衬衫外加衬衫外套/夹克）防“两件衣服融成一件”：内外层分别点名、写清每层露出哪些部位（领子、袖口、下摆），明确禁止材质与门襟融合；用三分之四侧身让内衣层、外层、裤子边界分开，最后按领口→袖口→袖窿→侧缝→下摆逐项验图** — [TryBuy.in（trybuy.in）](https://trybuy.in/blogs/trybuy/ai-menswear-layering-prompts-shirts-overshirts-jackets) · 教程/文章 · 许可标注:未标注
- **#1389 衣服最容易坏在三条“边”：领口（圆领被加上翻领、V 领变圆、尖领变圆）、袖子（两袖不等长、袖窿悬空、罗纹袖口被抹平、装袖变插肩）、下摆（弧形下摆被拉直、前短后长被对称化）；提示里要写“保留”而不是让模型发挥——领型、袖长与袖口、下摆形状、扣子个数逐项写死** — [iCreat AI（icreat.ai）](https://icreat.ai/blog/collar-hem-sleeve-details-break-ai-images-prevention) · 教程/文章 · 许可标注:未标注
- **#1430 双人同框先立“空间契约”：第一句就写“恰好两位虚构主角、无第三人、无背景路人”，A 固定画面左、B 固定画面右且不越轴，两人发型轮廓和服装颜色刻意拉开，只给一个互动动作并点名用哪只手；镜子、玻璃门、大堂、咖啡馆这类地点词会招来路人，要明确排除** — [黄果制片 Huangguo](https://huangguo.design/blog/shot-daily-03-two-character-blocking/en) · 实测 · 许可标注:未标注 · 次要子分类:2.5、6.6
- **#1482 服装要准就把“衣服块”放在最前、和场景分开：写具体色名（matte terracotta red）、版型、长度、领口、袖型、门襟、口袋、接缝、面料与垂坠，再加 do not alter garment；“golden hour/moody” 会偏色，手别挡住拉链口袋** — [Macgi](https://macgi.app/en/blog/ai-fashion-photography-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5、4.2
- **#1498 汉服按朝代写要先看四个部位：腰线高低、袖宽、领型、裙褶；唐＝裙系胸上、袖最宽、交领或圆领袍，宋＝窄袖、素色、外罩长褙子，明＝袄在裙外、立领配金属扣、马面裙，清代旗装（侧襟盘扣、无交领）不是汉服而是旗袍的源头** — [Chinese Clothing Guide](https://www.chineseclothingguide.com/hanfu-by-dynasty/) · 教程/文章 · 许可标注:未标注
- **#1514 机能风（techwear）要写“看得见的构造”而不是“黑色衣服”：压胶接缝、防风门襟、可调袖口、抽绳锁扣、小腿处的扣带；外壳叠连帽衫、背心叠外壳、胸挂包压最上层的模块化层次；颜色以黑为主再到灰和橄榄绿，只在内衬、拉片或织带上出现一点功能色** — [PublicSelf](https://publicself.app/techwear-outfits) · 实测 · 许可标注:未标注
- **#1538 叠穿最容易在三个“交界处”出错：领口（衬衫领被画成外套内衬）、袖口（毛衣袖口吞掉外套袖子结构）、前襟开合处；按“缺失/粘连/凭空多出”三类分别修，并写明每层的顺序、开合状态和露出边缘** — [CartVisual](https://cartvisual.com/guides/layered-outerwear-ai-images) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.3、15.1
- **#1602 服装要“逐部件写规格”：面料与克重、领子、门襟（带数量，如 five brass shank buttons）、口袋（带位置）、明线颜色；编辑图里每次都重复同一句“保持一致”清单，用 wearer's left 而不是 left 固定左右；不想要的文字要点名具体位置（领口内侧无标签），笼统的 no text 不够** — [Blurbly（blurbly.ai）](https://blurbly.ai/prompts/nano-banana-2-clothing) · 实测 · 许可标注:未标注 · 次要子分类:4.2
- **#1618 穿搭图先定“场合”和“一件主导单品”：每层衣服写出可见的边界（衬衫下摆露出外套、大衣到小腿中部），只设一组主材质对比（厚呢 vs 光滑衬衫），用褶皱宽软/硬折当检查点；对比方案时固定姿势、取景、场景和光，只改一个穿搭关系** — [Flux 3 Tools（flux3.tools）](https://flux3.tools/ai-fashion-generator) · 实测 · 许可标注:未标注

### 4.2 面料与材质(28)

- **#381 丝带的结法、材质与系的位置：从整齐蝴蝶结到快松开的状态** — [で、AIはなんて？ リボンの種類・位置・巻き方](https://ai-nante.com/ribbon-prompt-guide/) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.1
- **#407 连裤袜与长筒袜：tights 不透、pantyhose 薄透，用 sheer / opaque / seamed 控制质感** — [UruruAILab タイツ・ストッキングのプロンプト](https://ururuailab.com/sd-prompt-socks-shoes/) · 教程/文章 · 许可标注:未标注
- **#429 骑士铠甲：先定覆盖范围，再换材质/地域；knight 会自动戴头盔，用 bareheaded 露脸** — [AI見本帳『騎士・鎧』のプロンプト見本](https://ai-mihon.com/article/20260924-4b64a24d) · 教程/文章 · 许可标注:未标注
- **#432 旗袍先定领、袖、丈三件事，再加花纹与小物；面料词 brocade / satin / velvet** — [Mitsune SD チャイナドレスプロンプト一覧](https://mitsune-ai.com/stable-diffusion-qipao-prompts/) · 教程/文章 · 许可标注:未标注
- **#701 刺绣（embroidery）要点名针法：只写 embroidery 会随机出缎面绣或机绣；写“缎面绣做花瓣、法式结做花心、回针绣做茎和字”，配木绣绷、亚麻底布和侧光显出线的立体** — [Pokanop AI Prompts & Skills](https://pokanop.github.io/ai/prompts/images/styles/craft-materials/embroidered-cross-stitch/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1
- **#776 中国皮影戏（shadow puppetry）：不是黑色剪影——是半透明的染色兽皮雕成镂空花纹、贴在棉布幕上由油灯从背后照亮，颜色靠透光呈现，镂空处最亮、叠片处变暗；要写侧身关节人偶、铆钉和细竹签** — [Director's Lookbook / pdoom.video / PromptCatalog / MOGE](https://directorslookbook.app/look/shadow-puppetry/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.5、5.7
- **#803 木片镶嵌 Marquetry：要的是“一块由切好拼好的木皮组成的板”，不是“印在木头上的画”——按明暗点名真实树种（枫木/桦木最亮、樱桃与橡木中间、胡桃深、乌木近黑、紫檀红），每块木皮的纹理方向在接缝处换向并顺着形体走，发丝般的接缝、缎面清漆，配掠射光；绝不写 painted on wood、wood texture overlay 或烧出来的黑描边** — [pokanop AI Prompts / PromptCatalog / Magic Eraser](https://pokanop.github.io/ai/prompts/images/styles/craft-materials/wooden-marquetry/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.7
- **#806 雕漆/剔红 Carved cinnabar lacquer：关键是“层”和“刻”——要写上百层漆堆出的厚度、斜刀刻穿后在刀口露出红黑（或红黑黄）交替的漆层、深浮雕纹样，光泽写成柔和缎光或旧蜡质包浆而不是高光镜面，否则会糊成一块红塑料；用 museum still life / cultural relic photography 比 ancient style 更像文物** — [CRAFT 世界工艺库 / AtomWords / FlowPix / Magic Eraser](https://www.craftheritage.world/technique/beijing-carved-lacquerware-diaoqi-china) · 实测 · 许可标注:未标注 · 次要子分类:8.1
- **#832 凯尔特岛屿艺术 / Book of Kells Insular illumination：要的是“金工般精密的交织”——无尽纽结 knotwork、喇叭涡旋 trumpet spirals、兽形 zoomorphic interlace 填满面板，再配地毯页 carpet page 或 Chi-Rho 大字；写在牛皮纸 vellum 上、矿物色红赭绿蓝，别写成普通凯尔特纹身贴花** — [Midlibrary / Heritage Ireland / Trinity College Dublin / Wikipedia](https://midlibrary.io/library/book-of-kells) · 教程/文章 · 许可标注:未标注
- **#903 裙子标签总表：长度 miniskirt / medium skirt / long skirt；廓形 pencil / bubble / circle / hoop / layered / asymmetrical skirt、half-skirt；结构 suspender / overall skirt、pinafore dress、high-waist；细节 cross-laced / side-tie / zipper / two-sided skirt、lace- / ribbon- / fur-trimmed；花色 plaid / gingham / pinstripe / floral print；材质 denim / leather / armored；叠穿 overskirt、petticoat、bike shorts under skirt；动作 skirt hold、holding own dress、skirt tug、curtsey** — [開発室RIN (rin87.com)](https://rin87.com/sd-skirt-prompt/) · 教程/文章 · 许可标注:未标注
- **#904 鞋类标签总表：颜色 ○ shoes / two-tone shoes / colored shoe soles；运动 sneakers / high tops；皮鞋 loafers / penny loafers / dress shoes / mary janes / flats / ballet slippers；高跟 pumps / wedge / stiletto / strappy heels；靴 ankle / knee / thigh / platform / lace-up / combat / work / rubber / cowboy / open-toe boots；凉鞋 gladiator / platform / sports sandals、flip-flops；和风 geta / okobo / zouri / tabi；动作 shoe dangle、holding unworn shoes** — [開発室RIN (rin87.com)](https://rin87.com/sd-shoes-prompt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.1、4.3
- **#957 材质质感词库（ZSky）：每种材质 = 物体 + 材质名 + 表面结构 + 光如何作用 + 触感形容词；丝缎 liquid silk with luminous sheen / 粗麻 visible coarse weave, loose threads / 粗棒针 visible knit stitches, soft fuzzy fibers / 天鹅绒 directional sheen, crushed velvet light and dark areas / 镜面铬 sharp specular highlights / 铜绿 green verdigris patina / 拉丝钢 fine directional grain lines, fingerprint smudges / 锈铁 flaking oxidation, pitted / 磨砂玻璃 translucent diffused / 切割水晶 prismatic caustics / 树皮 furrowed ridges, moss in crevices / 毛皮 guard hairs, backlit fur edges / 水珠 surface tension, beading** — [ZSky AI Blog](https://zsky.ai/blog/ai-texture-prompts-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3
- **#993 Seedream 5.0 pro/flash 坐标交互编辑：提示里用 <point>x y</point>（点选，模型自行判断影响范围）或 <bbox>x1 y1 x2 y2</bbox>（左上+右下，精确控制编辑区大小）；坐标归一化到 0–999（左上 0,0、右下 999,999，按宽高各分 1000 份换算）；可跨图引用：Use the subject in Image 2 <bbox>…</bbox> to replace the subject in Image 1 <bbox>…</bbox>** — [BytePlus ModelArk Docs](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedream-5-0-pro-editing-guide) · 教程/文章 · 许可标注:未标注
- **#1103 服装褶皱要写「材质重量＋受力锚点＋当前动作」：先定面料（蜡帆布、厚羊毛、软亚麻、硬皮革、雪纺…），再写哪里被拉伸、压缩、托起（肩缝、肘弯、腰结、袖口、下摆），最后由身体动作给褶皱一个原因；一次只让一件主服装承担细节** — [ArcLoop](https://arcloop.ai/handbook/zh-CN/clothing-folds-and-material-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#1115 面料写实“面料句”：用 构造＋重量＋光落在哪里＋一处磨损 代替 glossy/soft/heavy 等无尺度形容词；针织写 V 字纹与麻花宽度、牛仔写斜纹与缝线泛白、真丝写“每道褶脊一条铅笔线宽的高光”** — [PROMPTUARY](https://www.promptuary.studio/blog/realistic-fabric-prompts) · 教程/文章 · 许可标注:未标注
- **#1157 衣服不再像塑料：只点名一种布料并让它“不听话”（棉在肘部起皱、羊毛有绒、亚麻折痕、皮革哑光颗粒），要 matte，让侧窗光在褶皱上断开，领口有厚度、袖子在肩缝受拉、下摆有重量** — [Scro](https://www.scro.io/posts/fabric-texture-not-plastic-clothes) · 教程/文章 · 许可标注:未标注
- **#1179 服装面料特写：写“结构+光的行为”而不是材质名；针织写针法与线圈、缎面写长条柔光、牛仔写斜纹与褪色缝线；侧光出纹理、大柔光出缎光** — [femimg Blog（femimg.com）](https://femimg.com/blog/fabric-texture-closeups-in-ai-fashion-images) · 教程/文章 · 许可标注:未标注
- **#1219 服装六层描述顺序：品类（trench coat）→版型轮廓（oversized / tailored / A-line）→面料与质感（brushed wool、raw denim）→颜色与图案（dusty sage、houndstooth）→收尾细节（手缝线、玳瑁扣、毛边下摆）→穿法（tucked、belted、layered over a turtleneck）；亮面材质要补光源词** — [Floniks Learn（floniks.com）](https://floniks.com/learn/prompting/describing-clothing-and-wardrobe) · 教程/文章 · 许可标注:未标注
- **#1273 衣服褶皱别只写 wrinkled：按面料写褶皱“性格”（丝绸垂坠软褶、皮革硬折痕、棉布随意褶），再写褶皱的成因（身体动作、坐姿压出的膝盖/臀部褶、走动时裙摆飘动）和光影（褶皱里的柔和阴影）** — [ChooseAI 工具导航（chooseai.io）](https://www.chooseai.io/news/579/) · 教程/文章 · 许可标注:未标注
- **#1342 针织衫按“基础公式”逐格写：景别＋廓形＋单品＋纱线材质＋主针法＋一个次要细节＋具体颜色＋成衣工艺＋光；针法用具体名（2x2 麻花、蜂巢、设得兰蕾丝、梯形脱针），纱线写重量档；侧光让麻花立体、逆光让马海毛起光晕** — [The Fabricant（thefabricant.com）](https://www.thefabricant.com/post/guide-to-ai-knitwear-prompt-presets) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1
- **#1357 换装/上身图守住接缝、垂坠和面料：参考图要平铺正面、光线均匀、长边 ≥2000px 且去皱（AI 会把褶皱当设计复制）；提示里写面料克重与工艺（400gsm 羊毛、硬挺肩线、双针明线）＋一句“锁定句”保留接缝/纽扣/口袋位置/下摆长/印花比例；选能展示服装结构的姿势，100% 放大核对** — [Fashion AI School Lab（lab.fashionaischool.com）](https://lab.fashionaischool.com/news/ai-virtual-try-on-keep-seams-drape-fabric-texture) · 实测 · 许可标注:未标注 · 次要子分类:4.1、15.1
- **#1365 Z-Image Turbo 图生图/参考工作流参数：蒸馏 8 步、CFG 固定 0（负面提示失效，改用肯定式摄影描述）；img2img 去噪 0.18–0.35 防止脸漂（调光调色 0.18–0.22、换装换材质 0.25–0.32、大改 0.35–0.38）；FP16 出纯黑图要强制 bf16** — [Qwen Image Editor Blog（qwenimage-editor.com）](https://www.qwenimage-editor.com/blog/z-image-turbo-guide-comfyui-workflows-prompting-online) · 实测 · 许可标注:未标注 · 次要子分类:8.3、17.3
- **#1405 衣褶按“七种褶”来写而不是只写 wrinkles：管状褶（从一个受力点垂下的圆管）、尿布褶（两点之间下垂的桥形）、垂落褶（从多点落下、末端张开）、半锁褶（布料折过圆柱形肢体）、Z 字褶（被压缩的醉三角，如堆在脚踝的裤管）、螺旋褶（绕肢体扭转的压缩褶，如推上去的袖子）、惰性褶（落在地面上的布堆）；先写受力点、支撑面、堆积处，再写材质** — [Thivolan（thivolan-art.com）](https://www.thivolan-art.com/post/how-to-construct-the-7-folds) · 教程/文章 · 许可标注:未标注
- **#1450 和服与浴衣先在开头定“正式度＋面料＋层数”：正式和服是丝绸多层、领口下露出白色长襦袢（nagajuban）衬领，浴衣是单层棉麻；腰带要点名结法（太鼓结 taiko musubi / 文库结 bunko musubi）并补帯締め、帯揚げ；脚下写足袋＋草履或木屐、头上写具体簪种，否则模型给运动鞋或塑料发卡** — [GEMINIPROMPT.id Blog（geminiprompt.id）](https://geminiprompt.id/blog/how-to-prompt-gemini-for-traditional-japanese-kimono-and-yukata-designs) · 教程/文章 · 许可标注:未标注
- **#1554 服装褶皱写“面料名＋重量与表面＋褶皱动作词＋侧光＋镜头”五件：丝绸 cascading folds、棉 crisp folds/pressed creases、丝绒 deep rounded folds、雪纺 floating ripples、织锦 sculpted pleats；别写 nice folds / soft fabric，平光等于平布** — [Fashion Prompt AI](https://fashionpromptai.com/photorealistic-fabric-folds-prompts-2/) · 教程/文章 · 许可标注:未标注
- **#1555 室内/家居场景最怕“尺寸感错”：用具体数字当比例锚点（三人沙发约 2.2 米、床头柜顶与床垫面齐平、书桌 75 厘米、桌下净空 65 厘米、书架每格深 30 厘米），主光源只写一处，材质写到具体面料，主角家具只挑 2–3 件** — [图叮AI博客](https://tudingai.cn/blog/202604/gpt-image-2-home-furniture-scene-composite/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.1
- **#1634 面料按六个轴写成可观察的行为——光（哑光/定向光泽）、褶痕（在哪起皱、硬折还是软皱）、体积（贴身还是撑开）、垂坠（纸感折角/液态流淌）、表面（织纹、绒毛）、运动；版型改写成裁剪点，并且每件衣服至少写一处“绷紧”和一处“松垂”** — [LookTwinStudio（looktwinstudio.ru）](https://looktwinstudio.ru/webinars/refusal-index/materials/01-master-prompt-tkan-i-posadka/) · 教程/文章 · 许可标注:未标注
- **#1650 服装提示词按“主体＋服装类型＋面料＋版型＋颜色＋搭配＋姿势＋场景＋光线＋用途”十段写，面料要写它怎么垂、怎么折、怎么反光，再加一行纠错：多余纽扣、袖长不对、过度磨平的面料纹理** — [maxmaker.si Blog（德语）](https://maxmaker.si/de/blog/detail/GPT-Image-2-Fashion-Prompt-Guide-From-Outfit-Concepts-to-Virtual-Try-On-Visuals-3382f6ab0579/) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.1、6.1

### 4.3 穿着状态与穿脱(2)

- **#93 off shoulder 与 strap slip 的区别** — [Danbooru Wiki (社区维基，无明确开源许可，仅摘要+短标签)](https://danbooru.donmai.us/wiki_pages/strap_slip) · 社区维基 · 许可标注:无明确许可(仅摘要/链接)
- **#403 翼的特殊形态词：单翼、左右不同、腰翼、翼臂、脱离身体的翼、破损翼** — [イラストプロンプト大全 ケモミミ・ファンタジー（Wings）](https://illustprompt.com/fantasy) · 教程/文章 · 许可标注:未标注

### 4.6 服装提示公式与选择顺序(1)

- **#158 服装选择顺序：场面→氛围→形状，袜长要区分** — [METACAMP：ABYSS 衣装プロンプト総合ガイド](https://meta-camp.net/clothing-guide-prompt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.1

### 4.9 其他/待细分(1)

- **#450 机甲少女：只写 mecha girl 不够，要把装甲、兵装、内部机构、推进器逐项点名** — [で、AIはなんて？ メカ少女を描くプロンプト集](https://ai-nante.com/mecha-girl-prompts/) · 教程/文章 · 许可标注:未标注

## 5 光影氛围(161 条)


### 5.1 光源与方向(75)

- **#15 光线先给“来源”：窗光/侧光示例** — [DEV / Prompt Image Atlas](https://dev.to/promptimageatlas/midjourney-lighting-prompts-give-the-light-somewhere-to-come-from-41oe) · 实测 · 许可标注:未标注 · 次要子分类:5.6
- **#53 Danbooru 光照标签分组 tag_group:lighting** — [Danbooru Wiki (社区维基，无明确开源许可，仅摘要+短标签)](https://danbooru.donmai.us/wiki_pages/tag_group:lighting) · 社区维基 · 许可标注:无明确许可(仅摘要/链接)
- **#83 ffdkj 热度榜：光照/氛围标签** — [GitHub ffdkj/ffdkj-Danbooru_Tag-Chinese-English-Translation-Table (MIT；数值为 2026-10-24 抓取的 post_count)](https://github.com/ffdkj/ffdkj-Danbooru_Tag-Chinese-English-Translation-Table) · 标签表/词频 · 许可标注:MIT
- **#124 Illustrious 光照标签实测：写光源和时间，而非形容词** — [SirenRender Prompt Library](https://prompts.sirenrender.com/illustrious/lighting-prompts/) · 实测 · 许可标注:未标注 · 次要子分类:5.2
- **#126 光的方向与“窗光/射入光”标签** — [で、AIはなんて？ 光のプロンプト大全](https://ai-nante.com/light-prompt-guide/) · 教程/文章 · 许可标注:未标注
- **#130 十种可点名的打光（PixAI 大师之路 Part 5）** — [PixAI Blog 大師之路 Part 5](https://blog.pixai.art/zh/cinematic-lighting-depth-ai-art-zh/) · 实测 · 许可标注:未标注
- **#140 写实向 Illustrious 光照分组词表** — [Tenofas Illustrious Realism Prompt Guide v2.0](https://www.tenofas.ai/wp-content/uploads/2026/02/Illustrious_Realism_Prompt_Engineering_Guide_v2.0.pdf) · 实测 · 许可标注:未标注
- **#167 Illustrious 光照标签副作用笔记** — [スタジオ真榊 画像生成プロンプト大辞典（illustrious向け）（ライティング）](https://studiomasakaki.com/articles/10051055/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.4
- **#237 Illustrious 20 个光照标签实测：写光源和时间，不写形容词** — [SirenRender Illustrious Lighting Prompts（20 tags tested）](https://prompts.sirenrender.com/illustrious/lighting-prompts/) · 实测 · 许可标注:未标注 · 次要子分类:5.2
- **#308 光的基础四轴：方向/强度/质感/阴影** — [noplog ライティングプロンプト大全](https://noplog.com/blog/2026/08/28/lighting-prompts/) · 实测 · 许可标注:未标注
- **#318 白色呼气：white breath / steam from mouth / visible air** — [で、AIはなんて？ 息・呼吸のプロンプト完全ガイド](https://ai-nante.com/breath-prompt-guide/) · 教程/文章 · 许可标注:未标注
- **#359 夜景光源分别实测：霓虹/街灯/车灯/灯饰/月光会改变背景物件** — [Kawaii Prompt Lab 夜景の光源別検証](https://kawaiipromptlab.com/tips/night-light-source-comparison/) · 实测 · 许可标注:未标注 · 次要子分类:5.2、5.4
- **#388 BFL 官方光照写法：来源、质感、方向、色温、与表面的作用五项** — [Black Forest Labs Prompting Guide（Style & Lighting）](https://docs.us.bfl.ai/guides/prompting_unified_style) · 教程/文章 · 许可标注:未标注
- **#495 美食摄影布光速查：实心食物用侧光、饮品与蒸汽用逆光、平铺用柔散光，永远别写 good lighting，写色温** — [Morphed Nano Banana Prompts for Food Photography](https://morphed.app/blog/nano-banana-prompts-for-food-photography) · 实测 · 许可标注:未标注
- **#511 商品摄影布光词典：柔光箱=一条干净矩形高光、条灯勾瓶身两侧、逆光让液体发光、低调只照前缘** — [Overs Lighting words that work in AI image prompts](https://www.overs.studio/guides/lighting-terms-for-ai-prompts) · 教程/文章 · 许可标注:未标注
- **#521 二次元光向实测：rim lighting 最稳最戏剧，side lighting 常被风格 LoRA 抵消，直接写“脸颊三角光”会变成贴纸** — [ノラ【検証】AIイラスト 光の方向 プロンプト（note）](https://note.com/stray_dog0012/n/n833acd0f7bd1) · 实测 · 许可标注:未标注
- **#587 体积光“四件套”顺序：光源 → 切口 → 介质 → 光束形状；一次只选一种介质，密度用白话写** — [PromptMake: Volumetric Lighting Prompt Guide](https://promptmake.net/blog/volumetric-lighting-ai-prompts) · 教程/文章 · 许可标注:未标注
- **#589 十字绣风：要写“cream Aida 布上的 X 形十字针”，单写 embroidery 常出缎面绣或机绣；圆木绣绷给画面语境** — [pokanop AI Prompts: Embroidered / Cross-Stitch](https://pokanop.github.io/ai/prompts/images/styles/craft-materials/embroidered-cross-stitch/) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.2
- **#615 蝴蝶光（派拉蒙光）：主灯高位正对脸、几乎在镜头上方，鼻下投出小的对称蝴蝶形影子，下巴下方补光；别写 moody/dramatic，会被推成侧光** — [Imaginode](https://imaginode.ai/en/cinematic-techniques/lighting/butterfly-lighting) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3、5.6
- **#636 Adobe Firefly 官方写提示原则：至少三个词、不要写 generate/create、用“主体 + 描述词 + 关键词”的简单直接语言；逐步追加风格、光、情绪词，再用编辑器/Photoshop 收尾** — [Adobe HelpX](https://helpx.adobe.com/firefly/web/work-with-images/generate-images/writing-effective-text-prompts.html) · 教程/文章 · 许可标注:未标注
- **#637 羊毛毡（needle felt）：写“压实的散羊毛、每条边缘都有竖起的细纤维、戳针留下的小凹点、没有任何硬边、哑光吸光”；最好逆光让轮廓的绒毛发亮** — [Visual Sandbox](https://visualsandbox.com/techniques/styles/made-by-hand/needle-felt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.5
- **#644 伦勃朗光的三项验收：鼻影要和颊影接上、亮三角闭合且不大于眼睛、暗侧那只眼要有光和眼神光；只写 Rembrandt lighting 常只得到一张偏暗的暖色人像** — [Flashboards / Imaginode](https://flashboards.yaroflasher.com/learn/lighting/rembrandt-lighting/) · 教程/文章 · 许可标注:未标注
- **#645 分割光（split lighting）：主光正好 90° 侧面、不补光，脸被鼻梁到下巴的一条竖直明暗线分成两半；想保留暗部细节就写 8:1 的轻微补光** — [Floniks / Corte](https://floniks.com/learn/cinematography/portrait-lighting-patterns) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.7
- **#658 串灯散景人像：房间全黑、只留串灯；一张灯网挂在背景墙、另一串团在人物手里照亮脸；灯离人越远光球越大，写 f/1.4–f/2.8、对焦在近侧眼** — [Digital Camera World](https://www.digitalcameraworld.com/photography/portrait-photography/fairy-light-portraits-how-to-create-professional-looking-magical-photos-at-home) · 实测 · 许可标注:未标注 · 次要子分类:1.1、5.7
- **#684 荷兰黄金时代油画：柔和的北窗光从左侧进来、冷灰墙、深棕暗部、每个表面都精确描绘；它不是棕褐滤镜，也不是卡拉瓦乔式暗色主义——光是日光，气氛安静居家** — [Director's Lookbook](https://directorslookbook.app/look/dutch-golden-age/) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.4
- **#722 舞台追光（follow-spot）：一束硬光从前上方切进薄雾、光圈外全黑、灰尘在光束里闪；只放一个主体和一个清晰动作，安静的剧场感，与吵闹的 livehouse 频闪是两回事** — [SpicyAPI Stage Spotlight Haze](https://spicyapi.ai/create/styles/stage-spotlight-haze) · 实测 · 许可标注:未标注
- **#736 暗黑奇幻写法：先写一句固定不变的“风格契约”（媒介、明暗结构、单一光向、四色色板），再按前中后三层写景深，再写 1–3 个“剪影+一件道具+一个动作”的角色，光写成物理原因（“被下方篝火照亮”）而不是 dramatic lighting** — [Neta / Fiddl / PromptAtlas](https://neta.art/explore/guide/how-to-use-gpt-image-2-for-dark-fantasy-art) · 实测 · 许可标注:未标注 · 次要子分类:15.1
- **#743 金缮（kintsugi）：先写清“哪件器物、碎成几块、裂纹怎么走”，金线只沿真实断口走、细而微凸、在接点干净交汇；哑光釉、侧光扫过金线、单件器物加素净背景；最常见的翻车是满器乱窜的金色闪电纹、完好器物上画金线或熔化的金属** — [PromptAtlas / Director's Lookbook / LoRA AI / FaxianAI](https://promptatlas.co/prompts/kintsugi-art-prompt) · 教程/文章 · 许可标注:未标注
- **#779 火光（壁炉、篝火）照明：真实火焰亮度不够，影视里多是“画面里一团真火 + 藏在火的位置的暖灯”模拟；光源放低、颜色比肤色更暖、亮度不规则地慢慢闪烁、几乎不补光，让远侧脸和后墙沉进黑暗，火焰本身可以略微过曝** — [Flashboards / r/photography / Shotkit / National Geographic](https://flashboards.yaroflasher.com/learn/lighting/firelight/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.6
- **#785 实景光源与动机光（practicals / motivated lighting）：画面里看得见的台灯、窗、屏幕、霓虹只负责“交代光从哪来”，真正照亮脸的是画框外同方向、同色温、同软硬的隐藏光；实景灯本身比主光亮约一档但不能过曝，在不同纵深放几盏做层次** — [Geared Like a Machine / PremiumBeat / No Film School / Lighting for Digital Film](https://www.gearedlikeamachine.com/blog/practical-lights-on-set-making-lamps-and-screens-work-on-camera) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.3
- **#801 莳绘 Maki-e：意思是“撒出来的画”——金银粉撒在未干的漆上，所以要写“黑色漆面的镜面深度 + 颗粒状的金粉（由密到疏表现明暗）”，而不是平涂金色；再点名技法：平莳绘（微凸颗粒）、高莳绘（隆起浮雕）、研出莳绘（打磨后与漆面齐平），配侧光分开漆面反光和金粉闪点，大量留白** — [Kyuseido / Magic Eraser / FaxianAI / PromptCraft / EMC AI LAB](https://www.kyuseidotokyo.com/libraryofknowledge/an-introduction-to-maki-e) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.7、8.3
- **#840 短侧主光 Short-Side Key / short lighting：主光打在脸背离镜头的那一侧，镜头看向阴影面；近侧用黑旗做负补光让近颊保持暗——脸更立体、人物显得内敛克制；别写成 broad lighting（亮面朝镜头、脸显宽平）或 split light（近侧全黑）** — [Director's Lookbook](https://directorslookbook.app/look/short-side-key/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.7
- **#919 暗室不糊黑：dimly lit room + 一个具体光源（moonlight through window / streetlight through blinds / phone screen light / one small lamp / neon light through window）+ screen glow on the face；负面 extremely dark, pitch black, muddy colors；模型侧可用 noise offset LoRA** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/dark-room-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#935 Wildcards / Dynamic Prompts 批量变体：__outfit__ 从 wildcards/outfit.txt 随机取一行，{red|blue|green} 行内随机，{2$$ red|blue|green} 取两个；按 outfit / hair / makeup / expression / scene / lighting / accessory / pose 分文件，同一角色一次跑 30–50 张做 lookbook** — [aiofm.info](https://aiofm.info/en/guides/wildcard-prompts-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.4、17.4
- **#1007 光单独成轴的五问（Illustrious/WAI 动漫模型）：方向（相对人物与相机从哪来）→ 质（硬=影子锐利 / 软=包裹扩散）→ 时间与光源（太阳、天空、窗、烛、霓虹、月）→ 色（暖、冷或刻意冷暖对比）→ 空气（光与镜头之间：haze、bloom、bokeh、粒子）；五问都不答模型就回到“正面、均匀、略暖的棚光”的默认动漫脸；只在末尾贴 cinematic lighting 正是画面扁平雷同的原因** — [PROMPT ABYSS](https://promptabyss.com/light-color-prompt-master-guide/) · 实测 · 许可标注:未标注
- **#1051 光照六问清单：主光源是什么、从哪个方向来、硬光还是软光、什么颜色或哪两色对比、背景是暗是亮还是单独打光、光穿过或反射了什么；golden hour 要配方向，体积光一定要写介质（雾、尘、烟）** — [AnyToPrompt Blog](https://anytoprompt.net/blog/lighting-prompts-guide) · 实测 · 许可标注:未标注
- **#1093 布光三条规矩：写“光源＋方向＋色温”而不是“beautiful lighting”；一张图只有一个主光（补光、轮廓光、实景光源都是配角）；色温锁定一冷或一暖、最多再加一个点缀色，三种色温同框会让肤色发绿、阴影发脏** — [VideosPrompt](https://videosprompt.org/blogs/cinematic-lighting-prompts-glossary) · 教程/文章 · 许可标注:未标注
- **#1128 十一种布光的“可复制段落”：每种光都写光源＋方向＋质感并点名一个效果（伦勃朗三角光、侧分光要写 no fill light、烛光写 lit only by 和衰减、体积光必须有雾尘作介质）；一张图只留一个主光** — [getvivix Blog](https://getvivix.com/blog/ai-lighting-effects-prompts) · 教程/文章 · 许可标注:未标注
- **#1143 体积光（耶稣光）按“丁达尔效应”写：光源＋遮挡物（gobo）＋散射介质（按浓度三档选词）＋压暗环境光＋方向矢量；冷暖色温对比让光束边缘更清楚** — [Stellar Prompt Academy](https://stellarartprompts.com/academy/volumetric-lighting-god-rays-ai-prompts) · 实测 · 许可标注:未标注 · 次要子分类:5.7
- **#1170 14 种电影布光的中英双语提示词：伦勃朗、蝴蝶光、分割光、轮廓光、逆光剪影、黄金/蓝调时刻、霓虹、体积光、低调/高调、烛光、窗光、底光** — [VideoLens Blog（videolens.cc）](https://videolens.cc/en/blog/cinematic-lighting-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.5
- **#1184 别写 cinematic lighting：按“方向→软硬→光源/布光→色温→氛围”五层写，四个词胜过十个；并避开五组互相打架的光照词** — [Prompt Architects（prompt-architects.com）](https://prompt-architects.com/blog/206-lighting-vocabulary-for-ai-image-prompts-40-terms) · 实测 · 许可标注:未标注
- **#1220 用“光的职责”写布光而不是堆术语：主体→场景→主光源→方向→软硬→补光/阴影浓度→轮廓光→色温/时段；rim light 只在需要分离（暗主体+暗背景、产品、舞台）时加，否则会变成廉价发光描边** — [Hardest Stories（hardeststories.com）](https://hardeststories.com/ai-image-lighting-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.5
- **#1250 人像光三层写法（光源与方向 / 光质 / 情绪）替代“dramatic lighting”；明暗对照写“单一硬光、no fill light、半张脸沉入纯黑”；深肤色人像用具体肤色词（mahogany、espresso、amber undertones）+ 颧骨暖高光 + 轮廓光分离，并排除 ashy tones / washed-out** — [PhotoGPT AI Guides（photogptai.com）](https://www.photogptai.com/guides/complete-lighting-prompt-guide-for-portrait-photography) · 实测 · 许可标注:未标注
- **#1281 布光按摄影 briefing 写：光源＋方向＋质感＋签名光型，一次只测一种光型（伦勃朗、黄金时刻、轮廓逆光、柔光箱、分割光、阴天窗光），锁 Seed 只换布光那一行对比** — [stable diffussion AI 博客（stablediffussion.cn）](https://stablediffussion.cn/zh-cn/blog/stable-diffusion-lighting-prompts/) · 实测 · 许可标注:未标注
- **#1288 皮肤上的水珠要写“物理”而不是只写 wet：位置成簇＋随重力下滑＋折射/弯月面边缘＋水珠下放大的毛孔，配侧光或轮廓光打出高光，并限量“5–8 颗小水珠”防止整片塑料感** — [selfielab blog（selfielabstudio.com）](https://selfielabstudio.com/blog/ai-art-tutorial-realistic-water-droplets-on-skin-20260211) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.5
- **#1313 系列图光线不漂移：每条提示词都锁“五个物理属性”（方向、软硬、色温、光源距离、明暗比），并把六套命名光线预设逐字复用；暖色室内写 3200K＋具体灯具位置＋subtle ambient fill，窗光写 window not visible in frame＋朝窗一侧 gentle wraparound** — [Apatero 博客（apatero.ai）](https://apatero.ai/blog/lighting-prompts-hold-across-image-pack) · 教程/文章 · 许可标注:未标注
- **#1322 双人人像先写“关系”再写颜值：用七层框架（人物一致性→关系设定→主次与站位→动作→服装协调→同一光源→负面约束）；动作只留一个克制的接触点，“快要靠近还没靠近”的瞬间最不容易崩** — [Enovace 博客（blog.enovace.com）](https://blog.enovace.com/zh/ai/2026/05/03/two-person-ai-portrait-method/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1、6.6
- **#1330 哭泣表情要写清“几滴泪、流到哪、眼睛什么状态”，并给脸一个光源：同样写“一滴泪”，逆光雨夜里几乎看不见，手机屏幕正面打光就清楚；伤心不一定要泪，姿势＋留白＋灰光也能撑住情绪** — [Veida AI Blog（veida.ai）](https://veida.ai/blog/ai-crying-filter-prompts) · 实测 · 许可标注:未标注 · 次要子分类:7.1
- **#1333 雨景是“光的事件”不是滤镜：先选雨的密度（毛毛雨/稳定雨/暴雨/斜风雨/雨后/玻璃上的雨），再放一个逆光或侧光让雨丝显形，地面要湿且倒影要“碎”而且和光源颜色位置对应；白天雨与夜雨是两套色板** — [Soul Cinema（soulcinema.homes）](https://soulcinema.homes/cinematic-rain-prompt) · 实测 · 许可标注:未标注
- **#1345 光影词分两个槽位写：方向词（侧光/逆光/顶光）管阴影与立体感，时段词（黄金时刻/蓝调时刻）管色温与情绪；“面向镜头微笑”这类逼着露脸的动作词会把逆光“扶正”成顺光，先删动作词再谈加权** — [刺猬星球 super-i（flowpix.work）](https://www.flowpix.work/image/ai-lighting-words.html) · 实测 · 许可标注:未标注
- **#1361 人像布光十种命名光型逐个可写：每句光都要答“方向＋软硬＋颜色”；一次只选一个光型＋一个柔光附件；别写“perfect lighting”（会被读成均匀明亮而失去形体），要主动写出阴影落在哪** — [Hullo Creative Studios（hullo3d.com）](https://hullo3d.com/blog/ai-portrait-lighting-prompts/) · 实测 · 许可标注:未标注
- **#1377 同一人像换 5 种布光块实测（GPT Image 2）：光照指令改动背景墙远多于改动脸——墙的左右亮度差从 −65 到 +76，脸却始终左侧更亮；逆光只让墙和发丝轮廓反转、脸没转；暗调的“脸跳出来”靠压暗周围而不是提亮脸；所以光源、脸、背景要分开写** — [ImagePromptBox（imagepromptbox.com）](https://imagepromptbox.com/guides/5-ai-lighting-prompts-tested-on-the-same-portrait/) · 实测 · 许可标注:未标注
- **#1381 奇幻场景当“可用地点”来写：先写五项简报（地形、存在理由、通路、比例参照、光源），再加一条故事痕迹；地基要落在宽岩台上、要有一条从入口连到落脚点的可走小路、放一个小人当比例尺、只用一个光照方向；先看缩略图再看细节，一次只改一处** — [Atlas Cloud（atlascloud.ai）](https://www.atlascloud.ai/blog/tips/minimax-h3-image-fantasy-scene-design) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.4、1.5
- **#1382 100 种画风×6 个模型盲评（2026-11）：同一场景同一提示，GPT Image 2.6 Sunburst 拿下 61/100 种画风、光照组 10 种全胜；写字（船名 MARA）准确率 GPT Image 2.6 Sunburst 196/200、Flux 3 193/200，Seedream 与 Nano Banana 只有六成左右；选模型按画风和是否带字来分** — [Kingy AI（kingy.ai）](https://kingy.ai/tools/ai-image-styles-tested/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5、5.7
- **#1393 烛光人像要写“一个极小、极暖、衰减极快、离脸很近的光源”：烛光约 1800K（家用钨丝灯 2700–3000K），应是深琥珀而不是讨喜的黄色；模型默认把整间屋子照亮、从正面打光，所以每条都写光源＋相对脸的位置＋颜色＋阴影四句；单烛举到胸口高度，别放腰部** — [PromptSyra（promptsyra.com）](https://promptsyra.com/christmas-eve-candlelight-portrait-prompts/) · 教程/文章 · 许可标注:未标注
- **#1409 光要写“从哪里来”，不要写“在脸上画出什么形状”：FLUX.2 [pro] 实测“a single scarlet rim light tracing forehead, nose, and jaw”约一半会在眉骨上画出一条霓虹红线，改成“backlight from behind her, outlining the edge of her profile”4/4 无红线；逐项替换时光线改动对画面影响远大于镜头、风格、主体，单写 24mm 几乎不起作用** — [Increation](https://www.increation.ai/blog/anatomy-of-a-prompt-red-rim-light) · 实测 · 许可标注:未标注 · 次要子分类:5.5
- **#1411 “塑料皮”和“过度纹理”是同一个问题的两端：删掉 flawless / perfect skin / 8K 这类“理想”词，改写成相机拍到的皮肤（可见毛孔、细绒毛、轻微色差、不修图）；但 every pore visible / hyper-detailed skin 会把脸变成贴图，应换成 subtle pores / gentle micro-texture；纹理量要随拍摄距离变，并让高光阴影属于同一个具体光源** — [getimg.ai](https://getimg.ai/blog/why-ai-skin-looks-fake-how-to-make-it-real) · 实测 · 许可标注:未标注 · 次要子分类:5.7、18.1
- **#1437 饮品道具（玻璃杯、冰咖啡、鸡尾酒）真实感靠“液体先对”：透明液体要透出杯后又有密度、色调和杯缘折射变形，奶咖/果昔要有重量和表面厚度；杯身反光只用一个光源、反光线随杯形竖直或弯曲，不要乱撒白色高光；杯后加一点阴影做分离，杯底要有接触阴影，液体/装饰/玻璃同一套光逻辑** — [AI Food Photo Hub（aifoodphotohub.com）](https://www.aifoodphotohub.com/blog/enhancing-ai-drink-photography-realism) · 教程/文章 · 许可标注:未标注 · 次要子分类:13.3
- **#1441 “电影感”靠灰阶层次而不是高清：AI 默认把亮部暗部都挤在中间调、没有真黑也没有真高光，再叠高饱和暖橙就成“糖水片”；光要写清从哪边来、冷暖、软硬、有没有轮廓（如“暖色侧逆光从左后方勾头发与肩，脸上少量柔和补光”），再加虚化前景遮挡物和空间介质（尘埃、薄雾、雨滴、光斑）制造纵深；光线质感、空气密度、灰阶关系作为整个系列不变的“审美常量”** — [什么值得买 社区文章（post.smzdm.com）](https://post.smzdm.com/p/ak8drz08/) · 实测 · 许可标注:未标注
- **#1457 想要“看得见的光”就按“逆光/丁达尔＋光源位置＋光束形态＋介质＋环境色调＋镜头状态”六要素写：逆光管“光从哪来”，丁达尔管“光显不显形”，没写雾、尘、烟、水汽这类介质，光柱就出不来；只写“逆光”容易整块发黑，要补“主体边缘发亮”** — [影贸港（movflow.tv）](https://m.movflow.tv/news/2117928439859253248) · 实测 · 许可标注:未标注
- **#1462 水下人像的“水感”靠头发、气泡、布料和光来交代，而不是写 underwater 一个词：头发写成围绕头部散开的光环、别贴在头皮上；气泡有方向地放在嘴边或脸侧表示呼吸与时间；长裙/薄纱在水里拉成烟雾般的拖尾；背光让身体边缘发亮，并给一个明确情绪** — [My AI Photoshoot（myaiphotoshoot.com）](https://myaiphotoshoot.com/blog/underwater-portrait-tips/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.4、5.5
- **#1473 光的词 38 种同图对比：写“光的质”（rim lighting、side lighting、soft shadows、diffused light、window light）几乎不改画面，写“什么时间的光”和“什么在发光”才大改——golden hour 让窗外变橙、overcast window light 让窗外变阴天、candlelight/lantern light 会把蜡烛灯笼直接画进去；质感词只当辅助并配合时间/光源词加权** — [AIプロンプト辞典（ai-prompt-jiten.com）](https://ai-prompt-jiten.com/guide/light) · 实测 · 许可标注:未标注 · 次要子分类:5.3
- **#1505 “屏幕光”写成唯一光源的物理行为：显示器冷白光（约 6500K）只照亮脸的正面、向两侧迅速衰减，太阳穴和耳朵落入黑暗；双眼眼神光是显示器的形状，下方再加一点不同颜色的键盘 RGB 辉光；另附“伪装成窗光的影棚主光”写法** — [Atlabs](https://www.atlabs.ai/blog/studio-lighting-ai-prompts-30-professional-setups) · 实测 · 许可标注:未标注
- **#1521 光线出问题按“症状→缺了什么→补一句”五对来修：平＝缺有方向的主光、硬＝缺补光（相机位约主光四成）、影子乱指＝缺“唯一主光源”声明、偏色＝缺具体色温、主体糊进背景＝缺轮廓光；场景词和光打架时先改场景** — [AI Free API](https://www.aifreeapi.com/en/posts/nano-banana-2-lighting-guide) · 教程/文章 · 许可标注:未标注
- **#1545 光影别写“电影感光影”，写一条完整的光线链路：光源在哪→经过什么（百叶窗、画外树叶、玻璃与清水）→落在哪个表面→随表面怎样形变；三套模板（百叶窗光带、人像叶影、玻璃杯焦散光斑）与出图三项自检** — [StartAI PS教程（istarry.com.cn）](https://istarry.com.cn/ps/ai-image-light-shape-prompt/) · 教程/文章 · 许可标注:未标注
- **#1549 Seedream 5.5（字节跳动 Seed，2026-11-09 发布）：多轮编辑未改区域像素级保留（官方演示同一张图连续改 100 轮）、原生 RGBA 透明背景直出、写实光线材质与皮肤更自然并减少过度光泽和过曝、小字密排更清晰；写法是“改一处＋保留清单”分句写** — [ByteDance Seed（Seedream 5.5 官方博客）](https://seed.bytedance.com/en/blog/more-realistic-images-more-stable-editing-across-100-rounds-introducing-seedream-5-5/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3、4.2
- **#1561 人像光型别只写名字，要写“光从哪来＋照到哪些面＋影子落在哪”：伦勃朗光看暗侧眼下三角亮区、环状光鼻影不连脸颊暗部、侧逆光只亮一侧发丝与肩缘；常见翻车（脸全亮不立体、整圈发光描边、整图偏色）各有一句改法** — [千鹿AI画布（qianlu.net）](https://qianlu.net/topics/ai-lighting/) · 教程/文章 · 许可标注:未标注
- **#1566 眼泪当液体来写：静帧先写“眼含泪光（glossy eyes）＋勉强的笑”，要出泪就按顺序写下眼睑先盈满→透明泪滴从下眼睑离开→沿两颊留下被侧光照亮的湿润泪痕；雨中哭可写雨水顺脸流下与泪混在一起；明写不嚎哭、不夸张表情** — [AICryingEffect](https://aicryingeffect.com/ai-crying-prompt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3
- **#1571 海景先分四组词再组合：时段与光（golden hour、moonlit ocean、overcast sky、solar reflection on water）、海况（calm sea、crashing waves、crystal clear water）、海岸地形（rocky shoreline、driftwood、coastal cliffs、turquoise lagoon）、水下（rays of sunlight underwater、kelp forest）；沙滩足迹与水下全景是实测难点** — [かごにー（kagony.net）](https://kagony.net/2025/06/18/stable-diffusion-summer-ocean-prompt-sample/) · 实测 · 许可标注:未标注 · 次要子分类:1.3、5.2
- **#1577 把环境本身当灯来写：雪地光＝阴天柔冷日光＋雪面像大反光板把光向上补进下巴和面部暗部（要轻柔，别写成戏剧性底光），并同时保住雪面高光与脸部细节；雾光＝雾里水滴散射让远处反差降低、逆光或侧光让空气发亮，纵深靠渐变灰阶而不是清晰背景，脸不能被雾吞掉** — [Ehyong 风格实验室（ehyong.com）](https://ehyong.com/style-lab/lighting/zh/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3
- **#1587 写实场景按“主体在具体地点做什么→景别与镜头感→光源与时间→真实质感与小瑕疵”四句写，光源写窗光/阴天/吸顶灯/招牌灯而不是 cinematic lighting；交代环境时别把背景虚化太狠，再加一个平常又具体的生活细节（湿人行道、摆歪的椅子、充电线）去掉图库摆拍感** — [Gemini Omni 提示词库（geminiomniprompts.org）](https://geminiomniprompts.org/zh/blog/nano-banana-prompts-for-realistic-photos/) · 教程/文章 · 许可标注:未标注
- **#1593 “cinematic lighting, 4k” 只会得到塑料蜡像皮肤：把光拆成三层写——光源向量（方向＋开尔文色温＋主辅光比）、空气介质（雾、蒸汽、灰尘让光束可见的丁达尔效应）、表面散射（皮肤次表面散射、湿路面各向异性反射、皮革微粗糙度），并给黑色电影百叶窗、赛博霓虹雨夜轮廓光、黄金时刻逆光三套配方** — [NavoKit（navokit.com）](https://www.navokit.com/en/blog/4k-cinematic-ai-video-volumetric-lighting-prompting) · 实测 · 许可标注:未标注
- **#1609 把光写成“灯光方案（Plan Lumière）”而不是氛围形容词：按“意图→光源→方向→反差（留在暗部的东西）→色温→成像”五层写，六个决定是光源、光源大小、方向、明暗比、色温、成像；用 negative fill 指定哪一侧压暗，避免脸被均匀照平** — [CreativeAI.fr（creativeai.fr）](https://creativeai.fr/prompt-lumiere-ia-plan-lumiere/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.7
- **#1625 光先于风格写：同一场景只改灯光句做对照——正面柔和自然光（均匀、低反差）、左侧强侧光（右脸可见阴影、高反差、雕塑感）、背光（肩部细轮廓光、前景偏暗、低调）；一次只用一个灯光概念，cinematic/dramatic 只定调不定光** — [Artlist Blog（artlist.io）](https://artlist.io/blog/ai-lighting-prompts/) · 实测 · 许可标注:未标注 · 次要子分类:5.7
- **#1645 FLUX.2 [klein] 没有提示词扩写（upsampling）——你写什么模型就看到什么：用 40–70 词的叙事句、主体放最前、重点写光源方向与软硬；蒸馏版 4 步 guidance 1.0、Base 版约 50 步，最多 4 张参考图；4B 为 Apache 2.0、9B 为 FLUX 非商用许可** — [Graydient Blog（graydient.ai）](https://graydient.ai/blog/flux-2-klein-guide) · 教程/文章 · 许可标注:未标注

### 5.2 时段与天空光(12)

- **#153 写天气对环境的影响，而不只是天气名** — [ZSky AI Blog（天气与氛围）](https://zsky.ai/blog/ai-weather-atmosphere-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3
- **#207 时间段七档：每档配光源与影子长度** — [で、AIはなんて？ 時間帯プロンプト](https://ai-nante.com/time-of-day-prompts/) · 实测 · 许可标注:未标注
- **#208 蓝调时刻与深夜：低饱和＋单点聚光** — [で、AIはなんて？ 時間帯プロンプト](https://ai-nante.com/time-of-day-prompts/) · 教程/文章 · 许可标注:未标注
- **#209 黄昏街角三件套：时间×地点×光向** — [りんかイラスト 夕暮れの街角](https://rinkaillust.com/prompt-library/guide/sunset-city-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.2
- **#210 黄昏情绪组合：逆光背影、顺光暖脸、剪影** — [りんかイラスト 夕暮れの街角](https://rinkaillust.com/prompt-library/guide/sunset-city-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.5
- **#283 星空画法：高对比+略高饱和+暗角** — [で、AIはなんて？ 星空・流星群のプロンプト集](https://ai-nante.com/ai-starry-sky-prompts/) · 实测 · 许可标注:未标注
- **#354 golden hour 的副作用：头发和眼睛会被染成金色** — [りんかイラスト golden hour（另参考 スタジオ真榊 大辞典）](https://rinkaillust.com/prompt/golden-hour/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、5.5
- **#534 长曝光光轨：写“光在拖尾、其余静止清晰”，不要让主体也糊掉** — [Director's Lookbook: Light Trails](https://directorslookbook.app/look/light-trails/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.4
- **#544 红外摄影要写“物理原因”：近红外下叶子发白/发粉、晴空与水面变近黑、云变亮白；别写 night vision / thermal / heat map** — [Imaginode: Infrared Film Look](https://imaginode.ai/en/cinematic-techniques/optical-effects/infrared) · 教程/文章 · 许可标注:未标注
- **#553 生物发光：别只写 glow——写光“打在什么材质上”、半透明体写次表面散射；环境比发光体暗 2–3 档，选无月深夜或洞穴** — [Hailuo AI: Bioluminescent Glow — Prompting Organic Light for Sci-Fi](https://hailuoai.video/pages/knowledge/bioluminescent-glow-prompting-organic-light-sci-fi) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1
- **#690 黄金时刻（golden hour）要写成三个槽位：太阳高度（地平线上 5–10°或日落前 30 分钟）、方向（机位左/右/主体后/机位后选一个）、色温（3000–3200K 蜜色）＋长影落在哪种地面；只写 golden hour 会得到“正午几何 + 橙色滤镜”** — [PromptMake](https://promptmake.net/blog/golden-hour-ai-prompt-keywords) · 教程/文章 · 许可标注:未标注
- **#978 把角色合成进新背景时的补光对位：先看背景板主光在哪（篝火低在左、月亮高在后）再设光源水平/垂直位置；光色直接取背景主光的 hex；夜景/火光亮度低于 1，调高会把撑氛围的阴影压平；同场多角色用同一预设同一数值；光从错的一侧来就像贴上去的** — [Layer Help Center (help.layer.ai)](https://help.layer.ai/articles/3133260205-relight-an-image) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、5.7

### 5.3 室内光源与色温(6)

- **#58 SirenRender 实测样例：回头 + cowboy shot / 室内暖光** — [SirenRender 公开页 (无明确许可，仅摘要+短标签)](https://prompts.sirenrender.com/) · 实测 · 许可标注:无明确许可(仅摘要/链接) · 次要子分类:2.1、6.4
- **#309 室内光源与色温：烛光/暖炉/灯笼 + low-key** — [noplog ライティングプロンプト大全（色温度・室内光）](https://noplog.com/blog/2026/08/28/lighting-prompts/) · 教程/文章 · 许可标注:未标注
- **#454 蒸汽朋克的暖光规则与做旧：gaslight/furnace glow 而非霓虹，加铜绿、煤灰、油渍** — [ArtPrompts Steampunk AI Art Prompts: 38 Brass Ideas](https://artpromptsgenerator.org/steampunk-ai-art-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、5.4
- **#465 FLUX 用 hex 色码精确指定颜色：色码配颜色名、绑定到具体物件、调色板 3–5 色** — [black-forest-labs/skills hex-color-prompting.md（MIT）](https://github.com/black-forest-labs/skills/blob/master/skills/flux-image-best-practices/rules/hex-color-prompting.md) · 教程/文章 · 许可标注:MIT
- **#910 混合色温要“给每种颜色指定真实光源”：至少两盏——暖的 2700K 钨丝灯/实景灯靠近人物、冷的 6500K 日光或夜色从另一侧进来，写清各自照亮脸和环境的哪一侧，并保留冷暖交界线；别习惯性皮肤橙、背景青而没有来源** — [Cinematique (vvsvs.pro)](https://vvsvs.pro/cinematique/color-temperature) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1
- **#1200 画内实景光源（practicals）写法：窗写“大小位置+玻璃状态+时间”，台灯写灯罩与色温，屏幕写行为不写内容；给亮度封顶（shaded/dim/across the room）、写“不过曝”和光落在哪，一个光池一盏灯，最多一主一辅两种色温** — [ViralClipLab（viralcliplab.com）](https://viralcliplab.com/practical-lights-ai-video-scenes/) · 实测 · 许可标注:未标注 · 次要子分类:5.1

### 5.4 特效光与透光(18)

- **#55 lens flare 三种形态与“不是 flare”的东西** — [Danbooru Wiki (社区维基，无明确开源许可，仅摘要+短标签)](https://danbooru.donmai.us/wiki_pages/lens_flare) · 社区维基 · 许可标注:无明确许可(仅摘要/链接)
- **#238 Neon Rain 实测样例：雨夜霓虹 + 行走回眸** — [SirenRender Neon Rain（4 seeds）](https://prompts.sirenrender.com/illustrious/neon-rain/) · 实测 · 许可标注:未标注 · 次要子分类:1.3、6.4
- **#239 赛博霓虹：两种冲突色光分到画面两侧** — [AutoWeeb（AI Anime Lighting Prompts）](https://autoweeb.com/blog/best-ai-anime-lighting-prompts-cinematic-soft-neon-and-emotional-scenes) · 实测 · 许可标注:未标注
- **#241 水与透明感：主水标签 + 光 + 色彩主题三件套** — [りんかイラスト 水・ガラス・透明感の表現タグ集](https://rinkaillust.com/prompt-library/guide/transparent-tags/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.2
- **#243 水下光效实测：caustics / god rays / bubbles / 水色** — [Kawaii Prompt Lab（水中の光・泡エフェクト検証）](https://kawaiipromptlab.com/tips/underwater-light-effect-test/) · 实测 · 许可标注:未标注
- **#275 魔法效果四型：光球/魔法阵/光束/粒子 + 属性词** — [で、AIはなんて？ 魔法詠唱のエフェクトとポーズ](https://ai-nante.com/magic-effect-prompts/) · 教程/文章 · 许可标注:未标注
- **#277 特效标签用量：每张 1–3 种、放在提示词后半** — [りんかイラスト エフェクトタグ集](https://rinkaillust.com/prompt-library/guide/effect-tags/) · 实测 · 许可标注:未标注
- **#278 魔法氛围短语库（自然语言补充）** — [カクヨム AI画像 備忘録（流庵）021 魔法・魔術関連](https://kakuyomu.jp/works/16817330657276297731/episodes/16817330658282781940) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.4
- **#310 光效进阶：轮廓光/光芒/镜头光晕/散景/电影感** — [noplog ライティングプロンプト大全（エフェクト）](https://noplog.com/blog/2026/08/28/lighting-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.5
- **#409 火焰四分法：fire / burning / embers / burnt，再用 huge + too many 把特效放大** — [で、AIはなんて？ 火・炎・爆発プロンプト集](https://ai-nante.com/ai-fire-flame-explosion-prompts-guide/) · 教程/文章 · 许可标注:未标注
- **#412 大气与后期特效速查：smoke、fog、chromatic aberration 要弱用** — [EdgeHUB Stable Diffusionのエフェクトプロンプト集](https://highreso.jp/edgehub/stablediffusion/effect.html) · 实测 · 许可标注:未标注
- **#436 赛博朋克夜景四层：空间 → 天气与介质 → 霓虹色（主色≤2）→ 用途比例** — [midjourney.wang Midjourneyでネオンのサイバーパンク都市を作る](https://midjourney.wang/ja/blog/midjourney-cyberpunk-neon-city-prompt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4、5.2
- **#586 耶稣光（god rays）三句修正：写遮挡物与光束数量、写每束光落在哪里、写“其余全在深影里”** — [ZOOOP Glossary: God Rays](https://zooop.ai/glossary/lighting/god-rays) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1
- **#624 蒸汽波（Vaporwave）与合成波要先分清：蒸汽波是梦幻、反讽、柔和粉彩——大理石半身像、棕榈、棋盘地板、罗马柱、旧系统界面、日文字；合成波是驾驶感、高反差霓虹** — [ArtPrompts / PromptAtlas / Vibeboard](https://artpromptsgenerator.org/vaporwave-synthwave-ai-art-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.3、8.4
- **#668 霓虹招牌要写成“能做出来的物件”：连续少弯折的玻璃管路径、亚克力背板与支架和电源线、光晕克制且保留管芯亮度；负面压掉过曝光晕、乱交叉管线和模型自造文字** — [PromptAtlas](https://promptatlas.co/prompts/neon-sign-design-prompt) · 教程/文章 · 许可标注:未标注
- **#699 黑光灯（UV blacklight）要“选择性荧光”：列出哪些材质会发光、哪些保持中性黑，再加一点很弱的中性补光只保住眼睛和下颌；否则整张图变成紫色雾或普通霓虹调色** — [FreeArtGen Blog](https://www.freeartgen.com/blog/blacklight-photography) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、5.6
- **#753 光绘摄影（light painting）：一个清晰的主体 + 一条有起点、路径和颜色逻辑的连续光迹 + 真实的暗场景；让光迹部分被主体挡住来交代前后关系，别写成随机霓虹乱画或矢量霓虹灯牌** — [PromptAtlas / Director's Lookbook / Olight](https://promptatlas.co/prompts/light-painting-photography-prompt) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5、5.1
- **#797 虹彩/镭射材质 Iridescent & holographic：先选一种光学模式——薄膜干涉（肥皂泡、油膜、甲虫壳、氧化钛）、衍射镭射箔、珍珠母层，还是投影全息；写“随视角变色”和单一硬主光下的锐利高光，而不是到处发光；虹彩应只出现在反射里，底色保持稳定，否则会变成霓虹塑料或科幻 HUD** — [Director's Lookbook / PromptAtlas / BudgetPixel / CraftPBR](https://directorslookbook.app/look/holographic-iridescent/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2、2.5

### 5.5 剪影与逆光轮廓(11)

- **#54 backlighting 逆光与 light rays / dappled sunlight 区分** — [Danbooru Wiki (社区维基，无明确开源许可，仅摘要+短标签)](https://danbooru.donmai.us/wiki_pages/backlighting) · 社区维基 · 许可标注:无明确许可(仅摘要/链接) · 次要子分类:5.1
- **#57 SirenRender 实测样例：逆光仰视的骑士** — [SirenRender 公开页 (无明确许可，仅摘要+短标签)](https://prompts.sirenrender.com/) · 实测 · 许可标注:无明确许可(仅摘要/链接) · 次要子分类:2.2
- **#125 Illustrious 上的轮廓光要用 backlighting, from behind** — [Promgrammer Style & Lighting Guide](https://www.promgrammer.com/en/guides/style-lighting) · 实测 · 许可标注:未标注 · 次要子分类:17.2
- **#457 花火写形状与距离：launched fireworks + light trails + distant，人物用 silhouette 与 rim light，前景压暗** — [PixAI 夏祭り・浴衣（花火の書き方）](https://blog.pixai.art/ja/summer-anime-prompt-august-scenes-ja/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1
- **#555 Synthwave（合成波）舞台：洋红线框网格通向低地平线 + 横条纹分段的巨大落日 + 纯黑剪影；太阳不能是平滑渐变** — [Visual Sandbox: Synthwave](https://visualsandbox.com/techniques/print/screen-and-digital/synthwave/) · 教程/文章 · 许可标注:未标注
- **#566 蓝晒 photogram 写法：植物、羽毛、剪刀直接摆在纸上的白色剪影；别让它变成“蓝图”式直尺线条** — [Director's Lookbook: Cyanotype Sun Print](https://directorslookbook.app/look/cyanotype-sun-print/) · 教程/文章 · 许可标注:未标注
- **#782 古希腊黑绘陶瓶（Attic black-figure）：人物是橙色陶土底上的光亮黑色剪影，细节靠“刻线”露出底下的陶色，只加白（常用于女性皮肤）和紫红两种点缀；先写技法、再写器型（amphora/hydria/krater/kylix/lekythos），别混进红绘的黑底与毛笔线** — [The Met / Museum of Cycladic Art / Morphic / Director's Lookbook](https://www.metmuseum.org/essays/athenian-vase-painting-black-and-red-figure-techniques) · 实测 · 许可标注:未标注
- **#1110 轮廓光实测（booru 训练的 Illustrious 系检查点）：rim light、edge lighting、hard lighting 都只出普通正面光；真正出轮廓光的是 backlighting, from behind，代价是人物背过身只剩侧脸** — [Promgrammer](https://www.promgrammer.com/en/compare/rim-light) · 实测 · 许可标注:未标注
- **#1297 光只定三格：从哪来（前/侧/后/上）、多软（影边糊还是利）、什么色（暖/冷）；逆光要同时写 backlight＋rim light，脸变暗就补 soft fill light on the face；伦勃朗光名字不灵就直接写“45° 侧上方＋暗侧脸颊小三角”** — [프레임프롬프트 FRAME（frameprompt.kr，韩语）](https://frameprompt.kr/guide/lighting-prompt) · 实测 · 许可标注:未标注 · 次要子分类:5.1
- **#1572 双人击掌图（同一句提示 45 个模型横评）：高分图都是“两只手臂从画面两侧伸入、袖口一深一浅好区分、接触点干净”；低分图共同点是手表手链挤在接触处、强逆光眩光压住手指、前景巨大手掌、第三只手臂混入、整组人只剩剪影** — [ImageBattle（imagebattle.ai）](https://imagebattle.ai/prompt/two-people-high-fiving-with-focus-on-their-hands/) · 实测 · 许可标注:未标注 · 次要子分类:5.1、6.5
- **#1641 黄金时刻逆光人像不让脸变剪影：暖光放在主体身后偏一侧勾出发丝与肩部轮廓，脸上另写“浅色墙面反射来的柔和补光”，暖色只留在高光、阴影保持相对中性，光源放在画框边缘或画外以免光晕盖住眼睛** — [WINDOWLIGHT Guides（windowlight.zimoos.com）](https://windowlight.zimoos.com/en/guides/golden-hour-backlight-portrait/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1

### 5.6 布光方案与光线原则(9)

- **#59 Anima 指南：光照要“物理兼容”** — [Civitai 公开文章 (无明确许可，仅摘要+短标签)](https://civitai.com/articles/35368/the-ultimate-anima-prompting-guidebook-all-you-need) · 教程/文章 · 许可标注:无明确许可(仅摘要/链接) · 次要子分类:5.2
- **#198 四灯布光：发光灯 + 双侧轮廓光 + 大面积补光** — [PHLEARN（Classic Pinup Photoshoot Behind the Scenes）](https://phlearn.com/tutorial/pinup-behind-the-scenes/) · 教程/文章 · 许可标注:未标注
- **#413 人像光三要素：方向、硬度、主光与补光比（3:1 自然、8:1 戏剧、16:1 低调）** — [AI Tools Guidebook Realistic Portrait Lighting Prompts](https://aitoolsguidebook.com/en/articles/realistic-portrait-lighting-prompts/) · 教程/文章 · 许可标注:未标注
- **#414 12 种可直接套用的人像布光句：loop、butterfly、clamshell、split、低调单光、烛光** — [AI Tools Guidebook 12 portrait lighting templates](https://aitoolsguidebook.com/en/articles/realistic-portrait-lighting-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.3、5.7
- **#513 Qwen Image 商品写实：点名真实灯组（三点布光、轮廓光、双柔光箱高调、渐变扫景），再加高光、接触阴影、反光板** — [Memons 24 Qwen Image Prompts for Product Photography](https://memons.ai/qwen-image-prompts-product-photography) · 教程/文章 · 许可标注:未标注
- **#998 影棚布光方案五式（SetMyLight 布光图转写成提示）：①羽化柔光伞主光（左前，斜扫而非直打）+ 右侧白泡沫板被动补光 + 后方网格八角盒轮廓光 → 端庄雕塑感时装 ②单灯打黄色滤片照向白布帐篷顶（右后高位 8–9ft，挡光板控溢光）+ 左侧大椭圆反光板 → 暖梦幻概念大片 ③带网格长方柔光箱左上方下压做主光 + 左后八角盒打头发肩线 → 冷峻雕塑感 ④粉色八角盒+网格右侧主光 + 两根绿色灯管竖放在人物后两侧做边缘光并入画 + 烟雾 → 赛博霓虹 ⑤左侧大伞反射主光 + 右后网格头发光 + 左侧聚光菲涅尔投一束暖色重点光 → 暖调奢华美妆** — [SetMyLight (siddology)](https://setmylight.siddology.com/setup/warm-gelled-fabric-tent-editorial-portrait-0ca995e9) · 实测 · 许可标注:未标注
- **#1066 黄金时刻光只写 golden 等于没写方向：每条提示必须选定四种布光之一（逆光轮廓/侧光/顺光带补光/日落后阴影光），逆光时还要写出把光反回脸上的具体表面（白衬衫、湿沙、浅色水泥路、玻璃栏杆、机位左侧反光板）** — [Make AI Photos](https://www.makeaiphotos.com/blog/golden-hour-ai-photo-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1
- **#1266 把片场布光语言翻译成提示词：主光／补光／轮廓光／场景实光四层，方向用钟点（key light at 11 o'clock），补光写成数字比例（2:1 商业、4:1 戏剧、1:6–1:8 电影感），轮廓光颜色定情绪，每个场景都加一个画内实光源** — [PAM AI Studio PAMLAB（pamistanbul.com）](https://pamistanbul.com/en/pamlab/set-lighting-ai-prompts-three-point) · 实测 · 许可标注:未标注 · 次要子分类:5.1
- **#1657 人像布光按“脸上的阴影形状”选：伦勃朗光（暗侧脸颊留光三角）、蝴蝶光（鼻下蝶形影）、分割光（半脸亮半脸暗）、轮廓光（背后勾边＋弱正面补光）；写光名的同时写方向和阴影软硬，改光时写明“只改光，脸/表情/姿势/服装/背景/构图不变”** — [공오삼 블로그（gongosam.com）](https://www.gongosam.com/blog/ai-portrait-lighting-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.5、5.7

### 5.7 明暗对比与阴影(29)

- **#56 Civitai 动态光照悬赏文：影响光照的通用词** — [Civitai 公开文章 (无明确许可，仅摘要+短标签)](https://civitai.com/articles/10376) · 教程/文章 · 许可标注:无明确许可(仅摘要/链接) · 次要子分类:5.1
- **#127 明暗对比与反射/折射标签** — [で、AIはなんて？ 光のプロンプト大全（コントラスト・反射）](https://ai-nante.com/light-prompt-guide/) · 实测 · 许可标注:未标注
- **#128 阴影演出：树荫光斑与半脸阴影** — [で、AIはなんて？ 陰影プロンプト](https://ai-nante.com/shadow-prompts/) · 教程/文章 · 许可标注:未标注
- **#129 戏剧阴影 + 时间段；不祥阴影反差用法** — [で、AIはなんて？ 陰影プロンプト（ドラマチック）](https://ai-nante.com/shadow-prompts/) · 实测 · 许可标注:未标注 · 次要子分类:5.2
- **#440 浮世绘风：告诉模型“这是印刷品”——木版、和纸纤维、套色错位，负面压掉阴影与立体** — [キータン プロンプト研究講座 第9回 浮世絵・水墨画のデジタル化](https://note.com/chocho3/n/ndc36f8f2189d) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.1、18.2
- **#532 黑色电影明暗：用“减法”写光——去掉 bright/well-lit/8k 这类提亮词，只定义一个主光和它的遮挡物** — [Hailuo AI Chiaroscuro AI Guide](https://hailuoai.video/pages/knowledge/mastering-chiaroscuro-film-noir-ai-shadows) · 实测 · 许可标注:未标注
- **#537 彩色玻璃风：要求“粗铅条分隔每一色块、平涂无渐变、无绘制阴影、块大而少”，像玻璃设计师而非画家那样写** — [Leadbitter Glass: Creating AI Stained Glass Designs That Can Be Manufactured](https://www.leadbitterglass.co.uk/create-stained-glass-image-using-ai/) · 教程/文章 · 许可标注:未标注
- **#584 青橙调色（teal & orange）：按亮度分色而不是全局染色——肤色与高光暖琥珀、阴影与背景青、中间调保持干净中性灰** — [Trending Photo Prompt: Teal and Orange Prompt](https://trendingphotoprompt.com/teal-and-orange-prompt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、5.4
- **#585 调色提示的四个杠杆：冷暖分布（在哪里暖、哪里冷）、反差（抬黑 vs 压黑）、饱和度（整体与选择性）、肤色锚点** — [LzyPrompt: AI Video Color Grading Prompts](https://lzyprompt.com/blog/ai-video-color-grading-prompts/) · 教程/文章 · 许可标注:未标注
- **#606 交叉冲洗（cross process）：单写 cross processed 只会得到通用滤镜——要写高光和阴影各往哪个方向偏、两端反向、反差升高** — [Visual Sandbox](https://visualsandbox.com/techniques/cinema/colour-grading/cross-process/) · 教程/文章 · 许可标注:未标注
- **#607 交叉冲洗成品词：E-6 反转片用 C-41 冲、黄绿高光、青色天空、阴影推蓝、肤色“发黄像黄疸”；它是刺眼酸涩的，不是暖色复古褪色** — [Director's Lookbook / ScreenWeaver / Méliès](https://directorslookbook.app/look/cross-processed/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3
- **#634 明暗对照（chiaroscuro）与暗色主义（tenebrism）：前者是有立体感的强对比，后者让画面大部分全黑、只留一小池光（卡拉瓦乔）；出图发灰时删掉 soft/bright/evenly lit，只留一个硬光源加方向** — [gptprompts.ai](https://gptprompts.ai/ai-image-styles/chiaroscuro-lighting-ai-prompts) · 实测 · 许可标注:未标注
- **#643 点彩的“视觉混色”写法：想要的颜色不要直接写，改写成两种纯色点的组合——草地写蓝黄点读作绿、阴影写紫蓝点，橙色写红黄点交错** — [Pixova Blog](https://www.pixova.io/blog/free-ai-pointillism-generator) · 教程/文章 · 许可标注:未标注
- **#706 野兽派（Fauvism）：只挑三四个饱和色、故意放在“错的地方”（绿色的脸、红色的影子、粉色的天），平涂大色块不混色；不是彩虹或调高饱和度** — [Director's Lookbook / OMORO / PromptAtlas](https://directorslookbook.app/look/fauvism/) · 实测 · 许可标注:未标注
- **#711 分离色调（split toning）：把两种颜色分别指定给“高光”和“阴影”、中间调保持中性灰；只写 moody 或 cinematic 会变成单一整体偏色** — [Imaginode / AtomWords](https://imaginode.ai/en/cinematic-techniques/color/split-toning) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1
- **#721 洛可可粉彩色板：粉蓝、玫瑰粉、开心果绿都调白到约一半饱和度，以奶油色为底、暗哑金点缀边缘；整张画没有黑也没有纯白，一出现硬阴影或黑轮廓就不再是洛可可** — [Visual Sandbox / Flora / PromptAtlas](https://visualsandbox.com/techniques/colour/period/rococo-pastel/) · 教程/文章 · 许可标注:未标注
- **#746 拉斐尔前派（Pre-Raphaelite）：一个穿中世纪长裙的人物站在浅浅的、开满“认得出品种”的花的前景里，没有纵深也没有雾；所有东西均匀受光、每片叶子每道衣褶都清晰，不进入阴影；宝石色不混合；模型最常回给的是发光柔焦的浪漫奇幻画** — [Visual Sandbox / FairStack / ArtStyles](https://visualsandbox.com/techniques/print/art-movements/pre-raphaelite/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1、8.1
- **#761 巴洛克绘画（Baroque / 暗色调主义 tenebrism）：一个硬主光从左上方打进、阴影不补光、只排一个清楚的动作沿左上到右下的对角线展开；光要分主次，靠结构和光制造戏剧感，而不是堆华丽道具** — [VideoCue / Glif / Grid Maker Pro / CapCut / PromptAtlas](https://videocue.io/looks/baroque-painting-caravaggio) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.3
- **#769 刮画（scratchboard）：画面是从一整块黑色墨层里“刮出”白线，不是在黑底上画白线；明暗只靠刮线疏密（密=浅、疏=深、不刮=纯黑），线条要顺着毛发、羽毛和形体走向，最亮的高光留给焦点** — [Visual Sandbox / PromptAtlas / Director's Lookbook / GNSI](https://visualsandbox.com/techniques/styles/painted/scratchboard/) · 教程/文章 · 许可标注:未标注
- **#790 达·芬奇式晕涂法 Sfumato：它不是模糊——要“保住一处清楚（通常是眼睛）、只指定几条边消散（脸颊、发际、肩线融进阴影）、用相近的明度和色温把人物和背景连成同一团空气”；写 sfumato at the jaw and temple 这种局部位置，不要写 blur、soft focus、foggy** — [Libelune (Medium) / J.M. Bonthous (Medium) / Art Styles Pro / AI Academy](https://medium.com/@libelune/the-art-of-dissolving-edges-how-to-create-sfumato-in-midjourney-a8276cda7681) · 教程/文章 · 许可标注:未标注 · 次要子分类:7.4、8.3
- **#808 银尖笔 Silverpoint（金属尖笔素描）：每一笔都细而清楚、不能擦也不能晕，所以明暗只能靠同方向的细排线和交叉排线一层层叠出来；线是浅银灰、日久氧化成暖棕，画在预先上了底料（常带淡色）的纸或板上，整体色阶窄而统一——别写成软铅笔晕擦或炭笔大块黑** — [Drawing Academy / Let There Be Prompt (Medium)](https://drawingacademy.com/silverpoint-drawing-technique-part1) · 教程/文章 · 许可标注:未标注
- **#809 灰调画 Grisaille：全用灰阶“画出雕塑”——选浮雕、壁龛、雕像、布褶这类本来就像石头的题材，一盏左上方的单光源，把明度压成四五个层级（最深的黑只留给缝隙和接触阴影），画出投在壁龛里的影子做错视立体；写 stone-like tones / sculptural shading，并明确 no color** — [ArtStyles / Art Styles Pro](https://artstyles.com/guides/how-to-draw-grisaille-painting-style) · 实测 · 许可标注:未标注 · 次要子分类:5.1、8.4
- **#815 刮擦装饰 Sgraffito：图像是“刮掉上层露出下层”得来的，不是画上去的——写清两层对比色（陶器上是彩色化妆土盖在陶胎上，墙面是两层不同色的灰泥），线条是清脆、有刀口斜边的刻线，凹槽里比表面低一点；和刮画板（黑墨层刮白线）分开：sgraffito 是陶或灰泥的真实厚度与质感** — [Wikipedia / ArtTechniques / British Ceramics Biennial / Wikisource](https://arttechniques.com/techniques/sgraffito) · 实测 · 许可标注:未标注
- **#1040 五层光效叠加公式：自然底光→一种影棚布光法→一种空气效果→一种色光→一种胶片/写实标签，每层只选一两个；防过曝要把阴影一侧也写出来，光向要“位置+软硬+造成的阴影”再配一个具名光源** — [ZeroSkillAI](https://zeroskillai.com/midjourney-lighting-prompts-cheat-sheet-2026/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、5.6
- **#1165 道具与物体“落地”写法：用 sitting on + 具体台面材质 + contact shadow directly beneath 杜绝悬浮/穿模；倒影与阴影要和同一光源一致，材质写清纹理与光泽** — [Prompt Library（promptlibrary.space）](https://www.promptlibrary.space/blog/how-to-prompt-ai-images-for-realistic-hands-props-and-physical-logic) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、13.1
- **#1259 手和硬物接触（以弹吉他为例）：别把 playing guitar 当氛围词，要写成“机械关系”——先锁物体几何（rigid straight neck、exactly six continuous strings），再给两只手分工（按弦手 thumb behind the neck、扫弦手前臂搭琴身＋接触阴影），用小饰品锁左右手，焦平面放在琴颈和两只手腕上** — [Promptayesha（promptayesha.com）](https://promptayesha.com/ai-cant-fret-a-guitar-without-breaking-fingers/) · 教程/文章 · 许可标注:未标注
- **#1329 颜色写“记忆色＋修饰词”，hex 只在官方支持的模型上用：FLUX.2 文档支持且要绑一个具体物件，Ideogram 明说提示文字里读不懂 hex（只认 JSON 模式或色板设置），Google/OpenAI 指南都不用 hex；配色给每色一个角色和位置并写 no other hues** — [Prompt Architects（prompt-architects.com）](https://prompt-architects.com/blog/563-colour-and-palette-prompting-getting-exact-colours) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.4
- **#1489 光影只调三个旋钮：光从哪来、亮暗差多少、偏冷还是偏暖；18 种光按要解决的问题分 6 家族（塑形/对比/夜戏情绪/环境/奇幻/电影感），每种光都给“失效条件”，一场戏只用一种主光，光影写在提示词最后一句** — [整点AI](https://www.zhengdianxue.com/archives/41810) · 实测 · 许可标注:未标注 · 次要子分类:5.1、5.2
- **#1494 湿发要写成物理特征而不是一个 wet hair：发束成簇、颜色变深更饱和、沿发束弧面的高对比镜面高光、贴到额头脖子处有接触阴影、发束边缘半透；卷发湿后卷更紧更分明、直发并成扁平发束；避免“塑料头盔”和“油腻”两种失败** — [PromptBx](https://promptbx.com/prompt/add-wet-hair-look) · 实测 · 许可标注:未标注

### 5.9 其他/待细分(1)

- **#348 风词 26 条件实测：fluttering 一词同时吹动裙子和头发** — [Kawaii Prompt Lab 風になびく髪と服 26条件検証](https://kawaiipromptlab.com/tips/wind-effect-descriptor-test/) · 实测 · 许可标注:未标注

## 6 姿势动作(129 条)


### 6.1 站立与全身姿态(40)

- **#12 位置与全身姿态标签（Waifu Diffusion/NovelAI 实测）** — [ゲーム開発65535](https://gamedev65535.com/entry/prompot_position/) · 实测 · 许可标注:未标注 · 次要子分类:2.1
- **#84 ffdkj 热度榜：姿势标签** — [GitHub ffdkj/ffdkj-Danbooru_Tag-Chinese-English-Translation-Table (MIT；数值为 2026-10-24 抓取的 post_count)](https://github.com/ffdkj/ffdkj-Danbooru_Tag-Chinese-English-Translation-Table) · 标签表/词频 · 许可标注:MIT
- **#85 Jio7 分类库：动作类高频词（已去除露骨项）** — [Hugging Face Jio7/danbooru-tags-classified (MIT)](https://huggingface.co/datasets/Jio7/danbooru-tags-classified) · 标签表/词频 · 许可标注:MIT · 次要子分类:6.4
- **#133 背影与回眸的稳定写法** — [Programming News（NovelAI 構図ガイド・後ろ姿）](https://factoryautomation.blog/%e7%94%9f%e6%88%90ai/novelai-composition-pose-guide/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#246 泳池/海边人像三章节与姿势要点** — [imageat Blog（Swimsuit Photoshoot Ideas）](https://imageat.com/blog/swimsuit-photoshoot-ideas-poses-pool-beach) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.5
- **#301 展示尾巴的基础构图：背影回眸** — [AI見本帳 『尻尾』のプロンプト見本](https://ai-mihon.com/article/20261008-00abad42) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.5
- **#392 身高差：同一地面、同一距离、平底鞋、从头到鞋都入画** — [Bijogen 身長差プロンプトの作り方](https://bijogen.com/blog/ai-height-difference-prompt) · 实测 · 许可标注:未标注
- **#460 芭蕾动作名可直接当姿势词：ballet dancer in arabesque / attitude / grand jeté 等 70 种** — [で、AIはなんて？ クラシックバレエのポーズ名プロンプト一覧70種](https://ai-nante.com/classic-ballet-pose-prompts/) · 实测 · 许可标注:未标注
- **#595 ControlNet OpenPose：骨架定姿势、提示词管其余一切；预处理器与模型要成对且匹配底模；控制权重的甜区** — [Generative Labs: Using OpenPose with ControlNet](https://www.generativelabs.com/insights/using-openpose-with-controlnet) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.2、17.4
- **#836 “被睡意打败的瞬间”姿势：不是睡着，而是困到撑不住——把提示拆成 [Pose][Interaction][Expression][Camera][Scene & Lighting] 五段写，每段只管一件事（抱枕揉眼、裹被贴枕、托腮点头），姿势与周围物件的接触写清楚** — [で、AIはなんて？ (ai-nante.com)](https://ai-nante.com/sleepy-moments-pose-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、6.4
- **#838 NovelAI V4.5 姿势词大全：187 个作例按 基本姿势/身体朝向/情绪动作/角色定番 分组——standing at attention、at ease、model posing、wariza、yokozuwari、fetal position、twisted torso、limp pose；很多姿势有“参考写法”二选一（squatting/crouching、bent over/leaning forward）** — [で、AIはなんて？ (ai-nante.com)](https://ai-nante.com/novelai-pose-prompts/) · 教程/文章 · 许可标注:未标注
- **#860 全身姿势标签总表（已收录页面 2026-11-06 改版后的新内容）：站姿 contrapposto / sway back / against wall / invisible chair，动作 curtsey、superhero landing、hopping、waking up，臂 v arms / w arms / t-pose / a-pose / reaching towards viewer / head rest，腿 crossed ankles / standing split / knees to chest / outstretched leg** — [開発室RIN (rin87.com)](https://rin87.com/sd-pose-prompt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.7
- **#861 手臂姿势 33 种（Illustrious-XL 实测）：arm across chest、arms across body、crossed wrists、self hug、arm pillow、head on arm、elbows on table、elbow on arm、hand on own hip + arm behind head（模特 pose）、ojou-sama pose、kabedon on viewer；arms behind back 单写多为下垂，要配 arm up；想稳定平举两臂用 spread arms 而非 outstretched arms** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/arm-poses-guide/) · 实测 · 许可标注:未标注
- **#932 OpenPose 姿势库 46 个日常/时尚姿势的自然语言写法（aiofm）：three-quarter turn（body turned 45 degrees, head facing forward）、contrapposto（weight on right leg, hip popped）、editorial lean、twist over shoulder、catwalk stride、legs sweeping to one side … 每条按模型家族加尾巴：Flux/MJ 加 natural weight distribution, believable anatomy；SDXL 加 detailed pose, anatomically correct；Pony/Illustrious 前置 score_9…；MJ 加 --ar 4:5** — [aiofm.info](https://aiofm.info/en/poses) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.7
- **#964 12 个模特动作词一次过率实测（各 40 张共 480 张，固定模板只换动作词）：站立单手叉腰 95% / 双手自然下垂 92.5% / 靠墙站 82.5% / 端坐椅子 80% / 回头看镜头 75% / 侧身坐台阶 70% / 回眸望远 65% / 迎面走来 55% / 侧身行走 40% / 边走边回头 30% / 盘腿坐 17.5% / 奔跑 15%——静态姿势训练图多最稳，叠加动作成功率相乘下降** — [FlowPix AI 提示词工程](https://www.flowpixai.com/prompt-engineering/aimotedong-094858.html) · 实测 · 许可标注:未标注
- **#977 游戏美术成品改图/改姿势的写法（Layer 各模型指南合并）：编辑句 = 动作（add/remove/replace/change）+ 精确目标 + 新东西 + 逐项列出保持不变（姿势、脸、披风、背景、画风）；改姿势时把容易漂的小件逐个点名（背带、徽章、靴子颜色），起始图用正面或 3/4 自然站姿全身图；换视角每次转 45°，侧/背面从最好的 3/4 结果再转，并用“描述场景”补写原图看不到的背面细节** — [Layer Help Center (help.layer.ai)](https://help.layer.ai/articles/6570842130-prompt-seedream-for-image-editing) · 教程/文章 · 许可标注:未标注
- **#1022 姿势四层叠加：角色→基础姿势→手臂/手部修饰→场景；同一姿势换手臂就换性格（叉腰=自信、抱臂=戒备、抱肘=不安）** — [EZ Character](https://ezcharacter.com/guides/ai-character-pose-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.2
- **#1039 姿势提示的八个部件：动作→重心→手臂与手（给手一件事做）→身体朝向→机位→景别→显出轮廓的贴身衣→素背景；动画关键帧要把“预备”和“随势”分开写** — [davinci（AI Pose Generator Prompt Guide）](https://getdavinci.ai/ai-pose-generator-prompt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5、6.7
- **#1074 姿势按四个轴写：姿态（站/坐/跪，最稳）、四肢（arms up、hand on hip，较稳）、动势（running、jumping，崩坏率高）、视点（from behind、looking back，较稳）；动势词绝不单独写，要用四肢＋视点“打锚”，或改用构えタグ（fighting stance、about to jump）** — [PROMPT ABYSS](https://promptabyss.com/pose-action-prompt-master-guide/) · 教程/文章 · 许可标注:未标注
- **#1113 动作不对称：自然动作要写“谁先动”（主导侧）、“谁来撑”（支撑侧）、重心从哪移到哪、一条动作弧线、一个滞后的次要物件和收势定格，避免左右镜像的“木偶”姿势** — [ArcLoop Handbook](https://arcloop.ai/handbook/en-US/motion-asymmetry-natural-action) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.4、6.5
- **#1131 姿势用“可见的身体力学”写：人数与身份→身体朝向→重心与四肢→手在做什么→头与视线→表情→接触；转身时头、肩、躯干、胯分别写朝向，动作写清处于哪一相（起跳/最高点/落地）** — [AI Scribbles](https://www.aiscribbles.com/guide/poses-gestures-and-expressions/) · 教程/文章 · 许可标注:未标注
- **#1236 时装人像的四个姿势模块：目录站姿（3/4 侧身、放松的 contrapposto、重心在后脚、下巴微收、轻微 S 线）、T 台中步（交叉步、外套飘动、明显胯部位移）、手框脸美妆特写、方块凳上的坐姿扭转（一膝抬起、视线离开镜头）；每个模块都配镜头与布光** — [Sider Blog（sider.ai）](https://sider.ai/blog/ai-tools/fashion-portrait-workflow-seedream-4-0-prompts-for-poses-fabrics-and-skin-tones) · 教程/文章 · 许可标注:未标注
- **#1251 自然姿势写“动词+理由”而非 pose：一张图只抓一个瞬间；摆拍时用重心落一条腿、身体侧转脸回正、找东西靠、给双手安排位置；每只入镜的手都要有任务，不重要时就故意藏起来；动作要匹配景别** — [Hallibus Guides（hallibus.com）](https://hallibus.com/guides/natural-poses-and-expressions) · 教程/文章 · 许可标注:未标注
- **#1267 姿势别只写 standing：写“重心”——哪条腿承重、另一侧膝盖弯、对侧髋抬高、肩膀反向下沉、头转 15° 下巴微收、两只手各干什么（对立式 contrapposto 五要素），再锁种子一次只改一个姿势描述** — [PicassoIA Blog（blog.picassoia.com）](https://blog.picassoia.com/6-tricks-for-better-poses-in-ai-art) · 实测 · 许可标注:未标注 · 次要子分类:6.7
- **#1282 写“动作还没做完的那一处”而不是姿势名：落地前的脚、没转完的骨盆、手里还在做的事、还挂在手臂上的袖子、比身体慢半拍飘起的衣摆** — [Kalsentic（blog.kalsenlim.com，韩语）](https://blog.kalsenlim.com/ai-lively-pose-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.3、6.7
- **#1298 姿势别写姿势名，按「身体朝向→腿→右臂/左臂→手→脸朝向与视线」逐部位写，并附一句“不变的东西”（脸、发型、服装、配色、画风、体型）；每种姿势预先配好“易崩点＋补救句”，角度变化放到下一次生成** — [copainter blog（blog.copainter.ai，日语）](https://blog.copainter.ai/pose-prompt-guide/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2、6.7
- **#1353 姿势分三层写：宏观姿势（站/坐/跪/跳）＋微观调整（胯倾、落肩、转头、指弯）＋“相机姿势”（相机站在哪：平视/低角/鸟瞰/过肩）；动词开头、必写景别与画幅比，风格化压低；20 条可套用的动作句与“僵硬/手怪/裁切/姿势被无视”四类排错** — [Promptsref（promptsref.com）](https://promptsref.com/ko/guide/the-best-20-midjourney-prompts-for-pose-1760511213652) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.2
- **#1385 用参考图改姿势的三个实测（Nano Banana 2.1）：坐姿要写“支撑”（坐什么、双脚落在哪、手搭在哪），走路要给两只脚不同任务（前脚踩平、后脚跟微抬、手臂反向摆），插兜要写拇指露在兜外；每个姿势都从原图重新出，不要链式接力；方向词也可能被反着执行，要逐项核对** — [Pixolm（pixolm.com）](https://pixolm.com/blog/ai-pose-changer-prompts) · 实测 · 许可标注:未标注 · 次要子分类:6.2、6.7
- **#1401 棚拍姿势从脚往上定：先给一个轻微的重心转移（一只脚稍前或一侧膝盖放软），肩膀转开 20–45 度再把脸转回光或镜头，下巴微微前送，两只手各给一个“轻接触”的任务（口袋边、袖口、凳沿、膝上），两只手别做同一个动作；坐姿坐在椅凳前沿防塌，眼睛要有明确的落点** — [Gampi（gampi.co）](https://gampi.co/blog/how-to-pose-in-studio-photography) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.2、6.5
- **#1435 躺姿不像“浮着的木板”：先定地面，再写每个接触点被压平（仰躺：后脑、肩胛、背部、脚跟；侧躺：肩、髋、膝外侧），侧躺时腰下沉、髋成最高点；至少弯一个膝或肘给身体一条动作线；头发朝地面散开铺平而不是像站立时垂下，长裙与袖子向四周落到地面** — [cv.cm 姿势参考](https://cv.cm/en/reference/lying-down-pose/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2、6.3
- **#1449 动作提示词要把“站/坐/走/跑”拆成重心、手、视线和节奏：一个镜头主要动词不超过两个；站姿的性格藏在重心和视线里（放松=重心落一条腿、倚墙=单脚平踩墙面且视线看侧方）；手要处于“半活动状态”（拇指摩挲、手指轻敲、半插兜露手腕）；动作写成“准备—执行—收束”三段** — [塔猴 AI观察者（tahou.com）](https://www.tahou.com/article/218201910850041861) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5、6.7
- **#1465 姿势词不听话时先换画面比例：SD 对每种比例有偏好姿势、而且爱把主体塞满画面；挑“天然藏手”的姿势（抱臂、张开双臂让手出框）降低坏手率；“倚靠”类姿势必须同时写出被倚靠的物体（柱子、墙、栏杆）** — [VeryIP（dotry.tistory.com）](https://dotry.tistory.com/438) · 实测 · 许可标注:未标注
- **#1481 姿势分 Pose（身体）/Gesture（手势）/Action（连续动作）三层写：先交代支撑面和重心（臀部接触椅面、双脚平放、重量落在后腿），再把身体朝向、头部朝向、视线目标拆成三个参数；手势写手掌朝向与手指状态，拿物写接触点** — [Coya's Site](https://www.coyafkyonline.site/notes/gpt-image-2/2026-10-09-12-pose-and-gesture) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5
- **#1513 倚栏杆姿势先选“握法”再定重心：手握栏杆于髋旁、单臂平放栏杆顶、双掌平按矮墙、前臂向后搭栏杆、扶楼梯扶手五种；栏杆只承担一点重量、握栏那侧肩膀放低、双脚着地；机位偏到一侧让栏杆斜穿画面，别让它横切腰部** — [Onpose](https://onpose.app/poses/travel/railing-poses) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5
- **#1537 姿势“自然”要写成六项姿势简报：一个可见动作＋重量落在哪（脚/椅子/墙/台面）＋每只可见手各一个任务＋视线去向＋机位关系（景别、高度、侧面、距离）＋关键接触点；难度按低/中/高阶梯往上加，交叉肢体、蹲跪、镜面、多人同时出现时最容易一起崩** — [Synthetic Actor Blog](https://synthetic.actor/blog/ai-influencer-poses) · 实测 · 许可标注:未标注 · 次要子分类:6.2、6.6
- **#1569 武侠/仙侠/古风姿势按“姿态卡片”写：每张卡固定题材、机位、看点、画幅四项——冲拳用强透视让拳头比脸大、持剑立绘用 3:4 竖构图当换皮模板、腾空回旋做视频首帧用 16:9、抱拳礼写清右拳左掌、盘膝运功配 1:1 与顶光光柱、回眸抚发靠肩胯三段不对称的 S 形** — [AI追光（aizhuiguang.tech）](https://aizhuiguang.tech/gallery/pose-prompts.html) · 教程/文章 · 许可标注:未标注
- **#1582 单人像姿势看三件事：手在做什么、身体朝向、重心在哪——身体转离镜头约 45°、重心放后脚让前膝微松前髋下沉、手臂与腰之间留空隙、额头微前下巴略收；手永远要有“任务”（插兜露拇指、轻触下颌、整理袖口），只给镜头看手的侧缘而不是手背或整个手掌** — [PoseLens（poselens.com）](https://poselens.com/guides/portrait-poses/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5
- **#1585 姿势从“支撑点”往上写：先说谁在承重（哪只脚、骨盆坐在座面哪里、肩或前臂靠在什么面上），再写躯干倾向与头部，最后才写情绪；动作只取一个瞬间（落地脚、后脚跟抬起、躯干转向、手的动作），左右用角色自己的左右，画面位置另写 on the left side of the image** — [Grow AI Skills（growaiskills.com）](https://growaiskills.com/learn/create-expressive-3d-characters-with-gpt-image-2-5/) · 教程/文章 · 许可标注:未标注
- **#1633 职业人像十种姿势的提示词拆法：站姿（双脚与肩同宽、肩后展、手臂与躯干留缝）、三分之四侧坐（椅子约45°、一臂搭椅背、脚踝交叉）、回眸、靠墙（身体与墙约45°、肩转向镜头、一膝微屈）、双手轻扣于腰前、手插口袋只插一半露拇指、托腮只用拇指或食指轻触** — [Secta Labs Blog（secta.ai）](https://secta.ai/blog/p/professional-photo-poses) · 教程/文章 · 许可标注:未标注
- **#1649 姿势提示词按“基础姿态＋手臂/手部修饰＋情绪或情境”三层叠加：别只写 sitting，写成 sitting cross-legged with hands on knees, looking up curiously，并写明坐在/靠在什么上面；避免 arms crossed 与 hands on hips 这类互相矛盾的组合** — [Neolemon Guides（neolemon.com）](https://www.neolemon.com/guides/ai-character-pose-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.2

### 6.2 坐姿(7)

- **#272 座法速查：座的地点×座法×多人座法** — [で、AIはなんて？ 座るプロンプト36集](https://ai-nante.com/sitting-prompts/) · 教程/文章 · 许可标注:未标注
- **#273 座姿三要素 + 难出座法的补强词（实测）** — [web制作屋の画像生成AI研究部 座るポーズのプロンプト](https://img-gene-ai.raizzenet.com/image-generation-ai-prompts-for-sitting-poses/) · 实测 · 许可标注:未标注
- **#274 抱膝坐与屈膝坐的标签组合（多模型对照）** — [iPentec 膝を抱えて座るポーズのプロンプト](https://www.ipentec.com/document/ai-image/image-generation-prompt-sitting-with-bent-knees) · 教程/文章 · 许可标注:未标注
- **#837 蹲姿 squatting 变体：先分清“蹲（脚撑体重）”和“坐（臀撑体重）”，再用 膝/脚跟/手/上身 四个维度组合——knees to chest、heel pop、hand on own knee、slouching；浅蹲用 hands on own knees + bent over，痞子蹲用 slav squatting + knees apart + arms on knees** — [で、AIはなんて？ (ai-nante.com)](https://ai-nante.com/squatting-pose-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5、6.7
- **#995 一张全身照 → 白底 lookbook 姿势表：同人同装 7 个姿势（正面插兜、3/4 侧、行走、背面、坐方块、倚靠抱臂、整理袖口）或 6 格俯拍自拍风（张开双臂、手伸向镜头、蹲姿托腮、竖拇指、盘腿、插兜）；输入照要清晰、头到鞋、正对、身前无包或物体（模型照抄看到的服装、看不到的就编）** — [Imaginode](https://imaginode.ai/en/tools/lookbook-pose-sheet-ai) · 实测 · 许可标注:未标注 · 次要子分类:6.1
- **#1321 坐姿不飘的写法：把“坐”拆成座具类型和高度＋膝/脚落点＋手放哪＋躯干倾向四件事，一条提示只写一个坐姿；高凳腿显长、低方墩膝盖弯得深、坐在椅沿前端要写双脚着地错开** — [ShootKits（shootkits.com）](https://shootkits.com/poses/seated-poses/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.7
- **#1601 坐姿三要素：写“坐在哪里”（sitting on a wooden chair / on the floor with cushions / at a cafe table / on a park bench）＋“手放哪里”（hands resting on her lap、hands on the table、hands resting beside her）＋“姿态气氛”（relaxed、back straight）；脚别扭就切 upper body，地板坐姿崩就再加一个垫子或坐法词** — [AIイラスト・プロンプト図鑑（animeprompt.doorblog.jp）](https://animeprompt.doorblog.jp/archives/15833174.html) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1

### 6.3 躺卧与睡姿(4)

- **#66 n714 姿势词库（体位/视线/手势/整体）** — [GitHub n714/stable-diffusion-prompt-library-zh_CN (MIT)](https://github.com/n714/stable-diffusion-prompt-library-zh_CN) · 仓库 · 许可标注:MIT · 次要子分类:6.1、6.5
- **#284 睡姿十种 + 瞳色词会让角色睁眼** — [で、AIはなんて？ 寝る姿勢のプロンプト10選](https://ai-nante.com/sleeping-pose-prompts/) · 教程/文章 · 许可标注:未标注
- **#285 睡姿要加权：on back/on side 1.3、俯卧 1.4 + 负面** — [AI見本帳 『寝る』のプロンプト見本](https://ai-mihon.com/article/20261003-93d8fa11) · 教程/文章 · 许可标注:未标注
- **#286 躺姿 Illustrious 实测：upside-down 与俯卧抬脚** — [イラ裏レシピ 寝姿・横たわるポーズ（Illustrious-XL）](https://iraura.net/situation/lying-guide/) · 实测 · 许可标注:未标注

### 6.4 动态与动作(17)

- **#78 tag-skill：动态表现词辨析** — [GitHub 1756141021/tag-skill (MIT)](https://github.com/1756141021/tag-skill) · 仓库 · 许可标注:MIT
- **#135 Illustrious 姿势标签实测 24 个** — [SirenRender Prompt Library](https://prompts.sirenrender.com/illustrious/pose-prompts/) · 实测 · 许可标注:未标注 · 次要子分类:6.1
- **#213 动作线与动感特效标签** — [iPentec 動きの表現プロンプト](https://www.ipentec.com/document/ai-image/image-generation-prompt-motion-lines) · 教程/文章 · 许可标注:未标注
- **#214 Illustrious 常用动感小抄：taking action / dynamic angle** — [Civitai よく使うプロンプト集(illustrious)](https://civitai.com/articles/13696/illustrious-favorite-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#215 Epic Action LoRA：动作电影感（仅记要点）** — [Civitai Epic Action LoRA](https://civitai.com/models/1733762/epic-action) · 教程/文章 · 许可标注:未标注 · 次要子分类:17.4
- **#245 湿发与动作：clinging hair / whipping hair / 拧干** — [で、AIはなんて？ 服が濡れる・髪が濡れる状態を作るプロンプト集（濡れた髪・動作）](https://ai-nante.com/wet-clothes-wet-hair-prompt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.1
- **#258 吃东西动作标签：咀嚼、咬下前一刻、吞咽** — [で、AIはなんて？ 食べる・食事シーンのプロンプト一覧](https://ai-nante.com/eating-prompt/) · 教程/文章 · 许可标注:未标注
- **#276 施法姿势八式：单手杖/双手杖/祈祷/举臂/前伸/指尖** — [で、AIはなんて？ 魔法詠唱のエフェクトとポーズ（詠唱ポーズ）](https://ai-nante.com/magic-effect-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.4
- **#302 动态姿势实测：jumping 易崩，改用 leaping / jumping rope** — [Kawaii Prompt Lab 動的ポーズ比較検証](https://kawaiipromptlab.com/tips/dynamic-pose-comparison/) · 实测 · 许可标注:未标注
- **#304 自然语言写跳跃：瞬间+前倾+低机位+风** — [Zenn PixAI Tsubaki.2 アクションポーズ検証](https://zenn.dev/satofun/articles/39b2d27ac8eb86) · 实测 · 许可标注:未标注 · 次要子分类:2.2
- **#347 头发飘动的方向与起因：逆风/顺风/奔跑/坠落/水中/马尾** — [AI見本帳 髪がなびく表現のプロンプト見本](https://ai-mihon.com/article/20261018-c38cec4d) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.1
- **#459 跳舞基础三件套 dancing, dynamic pose, dutch angle；加 looking afar 防止为看镜头扭断脖子** — [で、AIはなんて？ ダンスのポーズを再現するプロンプトまとめ](https://ai-nante.com/dance-prompt-guide/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2、6.1
- **#881 “出片/映える”姿势要和场景一起写：同样用 [Pose][Interaction][Motion][Expression][Camera][Scene & Lighting] 分段，多一段 Motion 写头发衣摆的运动；例：黄昏浅浪里赤脚笑着跑向镜头——前脚踩水溅起扇形水花、机位在胸高、竖幅全身、留大片晚霞天空** — [で、AIはなんて？ (ai-nante.com)](https://ai-nante.com/photogenic-pose-prompts/) · 教程/文章 · 许可标注:未标注
- **#1092 动作姿势别写“dynamic pose”：写定格瞬间的三要素——重心落点（weight shifted onto front foot）、发力方向（shoulder rotating forward, right hip driving）、预备/余势（coiled like a spring / momentum carrying torso forward），再按主动作→次动作→细节分层，并加环境反馈（扬尘、发丝被风扯、衣摆鼓起）** — [selfielab](https://selfielab.me/blog/creating-dynamic-action-poses-using-ai-movement-prompts-20260126) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1
- **#1185 FLUX 动态姿势/机位 LoRA 用法：权重 0.6–0.8 起步、0.8–1.0 更夸张但易崩；必须配“动作动词+机位+肢体描述”三类词才生效（TensorHub 权限：可免署名使用、可分享合并、可商用出图）** — [TensorHub Art（tensorhub.art）](https://tensorhub.art/models/851538912366083177/DYNAMIC-POSE-ANGLE-FLUX-Flux-or-v1.0) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1
- **#1337 姿势先过“剪影测试”：涂黑后仍看得出动作、能指出哪条腿承重、肘膝腕离开身体轮廓、一个主光；动作线从头经脊柱到承重脚；动态姿势取“峰值前后半秒”；机位高度改变姿势比任何肢体词都大，要写出来** — [LazyKiwi Blog（lazykiwi.ai）](https://lazykiwi.ai/blog/pose-reference) · 实测 · 许可标注:未标注 · 次要子分类:6.1、6.7
- **#1526 汗要写“原因＋位置＋重力”三件：一颗汗珠在发际线、因为台灯的热、慢慢顺太阳穴流下并带着一道高光；只挑两三个身体细节并各给理由（跑步后的汗、冷风里的鼻尖泛红、呼出的白气），无缘由的 glistening / dripping / glossy 会让整张脸变成油亮塑料** — [PromptWise](https://promptwise.com/prompts/realistic-ai-people-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.3

### 6.5 手部与手势(27)

- **#68 n714 手势与手部姿势词库** — [GitHub n714/stable-diffusion-prompt-library-zh_CN (MIT)](https://github.com/n714/stable-diffusion-prompt-library-zh_CN) · 仓库 · 许可标注:MIT
- **#231 手形与指势标签分组：握拳/一指/二指/三指/张开/双手** — [rin87 Stable Diffusion ポーズプロンプト集](https://rin87.com/sd-pose-prompt/) · 实测 · 许可标注:未标注
- **#232 手放在哪里：61 个“手的位置”标签** — [イラストプロンプト大全 ポーズ辞典](https://illustprompt.com/pose) · 教程/文章 · 许可标注:未标注
- **#233 手势变体：inward v / shaka sign / v over mouth / heart arms** — [aiaicreate 仕草・ハンドサインプロンプト一覧](https://aiaicreate.com/sd-prompt-gesture/) · 教程/文章 · 许可标注:未标注
- **#234 peace sign 要配角度标签才稳** — [りんかイラスト peace sign](https://rinkaillust.com/prompt/peace-sign/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#324 打伞不崩：先写伞柄形状、握的高度、另一只手的任务** — [AI TOOL LAB AI画像で傘を差すと崩れる 柄と手の指定](https://aska-if.com/2325.html) · 教程/文章 · 许可标注:未标注 · 次要子分类:13.1
- **#326 相合伞：只让一个人握柄，伞偏向另一人** — [AI TOOL LAB AI画像で傘を差すと崩れる 柄と手の指定（相合傘）](https://aska-if.com/2325.html) · 教程/文章 · 许可标注:未标注
- **#365 “举起来”的动作：写动作中途、手放在哪、重量感** — [jikuchiyo 持ち上げるポーズのプロンプト集](https://jikuchiyo.com/lifting-pose-prompt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.6、6.7
- **#669 软粉彩（chalk/soft pastel）：写“干颜料挂在纸齿上、凹处留空、手指晕开的边、表面散落粉屑、浅色叠在深色上不混、纸色透出来”，否则会回来一张平滑数字画** — [Visual Sandbox](https://visualsandbox.com/techniques/styles/painted/soft-pastel/) · 教程/文章 · 许可标注:未标注
- **#841 手势 hand gestures 29 种（Illustrious-XL 实测）：heart hands / four-finger heart hands / heart arms、x fingers、finger frame、triangle hands、finger gun、fox shadow puppet、steepled fingers、index fingers together、beckoning、shrugging……图形类手势容易把手画得过大** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/hand-gestures-guide/) · 实测 · 许可标注:未标注
- **#893 手放在自己身上的位置 50 余种：hand on own cheek / chin / forehead / head / neck / shoulder / chest / stomach / hip / thigh / knee / wrist / elbow，单双手版本（hands on own cheeks …），遮挡类 covering own mouth / covering one eye / covering face / peeking through fingers，以及 facepalm、interlocked fingers、hand in pocket、hands on lap** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/hand-poses-guide/) · 教程/文章 · 许可标注:未标注
- **#894 手势符号 29 种：v / double v / v over eye / v over mouth、gyaru v / double gyaru v、w / double w / w over eye、ok sign / double ok sign / ok sign over eye、thumbs up / double thumbs up / thumbs down、pointing at viewer / up / down / at self、index fingers raised、shushing、pinky out、\m/、money gesture、middle finger** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/hand-signs-guide/) · 实测 · 许可标注:未标注
- **#990 Danbooru 手势标签对照（MonAI，同一角色同一种子只换一个标签逐张对比）：beckoning、circle hands、claw pose、crossed fingers、cupping hands、double v、facepalm、finger counting、finger frame、finger gun、finger heart、fist in hand、fist pump、fox shadow puppet、gyaru v、hand glasses、hand of benediction、hat tip、heart hands、heart arms、horns pose、index fingers together、l hand、money gesture、o arms、own hands clasped、palm-fist tap、paw pose、pinching gesture、pinky out、pointing at self / at viewer、rabbit pose、salute、shaka sign、shushing、steepled fingers、stroking own chin、triangle hands、twirling hair、v over eye、v over mouth、vulcan salute、waving、x arms、x fingers、che vuoi (italian gesture)** — [MonAI Wiki](https://wiki.monai.art/en/prompts/hand-gestures) · 实测 · 许可标注:未标注
- **#1019 手要么握着道具要么出画：写“动词+物件材质+露出哪几根手指”，避开数手指、十指交扣、空手比划、两人手交握** — [Weblock AI Studio](https://weblockaistudio.com/learn/hands-and-fingers-in-ai-images/) · 教程/文章 · 许可标注:未标注
- **#1101 让手不崩的道具策略：先选「会把手形固定住」的道具（holding a cup 等），或干脆用 hands in pockets / hands behind back / close-up portrait 把手藏出画面；要露手才写 detailed hands, five fingers, natural hand pose，并配套手部负面词** — [PromptForge JP](https://promptforge.jp/blog/fixing-hands-and-anatomy/) · 实测 · 许可标注:未标注 · 次要子分类:13.1、18.2
- **#1186 ADetailer 修脸修手分开设：脸 denoise 0.3–0.4（>0.5 会换脸）、手 0.5–0.65（太低手指数不变）、全身用 person_yolov8n-seg 0.4–0.5；局部重绘分辨率设成模型原生 512/1024** — [Gera Tools（geratools.com）](https://geratools.com/adetailer-settings-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:17.3
- **#1221 坐姿五锚点：座具+躯干+双腿+双手+延续性（seat + torso + legs + hands + continuity）；写清座具类型与高度（高凳腿长、矮凳膝盖弯深、席地需写腿位），每只手分配到独立表面；漂浮、膝踝扭曲、手指融进衣服各有对应修正** — [WeShop AI Blog（weshop.ai）](https://www.weshop.ai/blog/how-to-generate-a-sitting-pose-with-ai-pose-generator/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.2、6.7
- **#1275 手握道具时变形的修法：蒙版只框“手＋接触阴影”（带 20–30px 手腕），道具表面留在蒙版外；肉的一侧羽化宽、道具一侧几乎硬边；提示词写握法几何（哪只手、几根手指可见、各落在哪、道具刚性不变），降噪 0.5–0.7、锁种子** — [Versely Blog（versely.studio）](https://www.versely.studio/blog/hands-deform-when-they-grip-a-product) · 实测 · 许可标注:未标注 · 次要子分类:13.1
- **#1308 手机拿不自然（拇指绕到背面、屏幕朝掌心、手指嵌进机身）时，把“拿着”拆成五件事写：哪只手、竖/横持、屏幕朝谁、拇指在哪、其余四指在哪，再加两条禁止（手指不嵌入机身、手腕不扭）** — [タメツク（tametsuku.com）](https://tametsuku.com/ai-image-smartphone-holding-prompt/) · 实测 · 许可标注:未标注
- **#1366 手部崩坏实测（Illustrious XL v2.0，每种 8 张同种子）：比 V 和双手捧杯都不崩，十指交扣 8 张崩 3；负面写 bad hands 只差 1 张（空负面崩 4），Hires.fix 只让线条更清晰不改指形；把 interlocked fingers 换成 own hands clasped 降到 1/8，已崩的手局部重绘去噪 0.8 九次成四次** — [りけろぐ（rikei-life.com）](https://rikei-life.com/hand-fix/) · 实测 · 许可标注:未标注
- **#1406 出图发布前的质检清单：100% 放大逐项看——手（五指、关节、握姿）、脸与眼（该对称处对称、牙不粘连、两眼方向一致）、文字（不要乱码，生成的字用真实排版替换）、边缘（光晕、双重轮廓、融化的边界）、重复（克隆的花纹或物体）、物理与透视（影子和光源一致、该直的线是直的）；再查比例与安全区、版权与真人肖像；可让多模态模型当第二双眼睛，但它报的问题要亲眼核对** — [AI Tool Garage（aitoolgarage.com，CC BY 4.0）](https://aitoolgarage.com/library/image-output-qa-checklist) · 实测 · 许可标注:未标注
- **#1417 AI 人像像“塑料模特”的三条动力学修正：约八成重心落在一条腿（承重侧髋抬起、对侧肩下沉形成 S 线）、手要有“物理锚点”（插口袋、捏翻领、搭桌沿、握包带，不要悬空摊开）、肩膀离开镜头轴 15–30 度再把头和视线转回镜头** — [AIPose](https://aipose.org/blog/pose-library) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1、6.7
- **#1469 “手拿商品”图要主动降难度：只要最简单的握法——商品平放在摊开的掌心或松松夹在两指之间，别写手指包住把手、交叉手指等复杂手势；画面裁到手本身、让商品当主角而不是手；出图逐项查手指数和长度比例、接触点是否陷进物体、手在物上和物在掌心的两道影子、皮肤是否过滑** — [Flami（flami.pro）](https://flami.pro/de/blog/produktfoto-mit-hand-ki) · 教程/文章 · 许可标注:未标注
- **#1550 运动动作图先定“球在哪”：只画一个瞬间（击球前留空隙／击中时球贴拍面／击球后看随挥），再写拍子与握法、身体腾空还是着地；审图顺序是从球→拍面→拍喉→握把→手→腿→地面接触与影子（网球反手、低位正手、发球抛球三例）** — [Creati.ai](https://creati.ai/blog/ai-in-industries/ai-sports-photography-prompts-for-realistic-tennis-action/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.7、15.1
- **#1595 坏手的根因是像素太少而不是负面词不够：全身图里手只占一小块，修法是遮罩手部→Masks to SEGS 把该区域放大到 512px→用 Flux 以 denoise 0.6–0.75、正向“two hands, five fingers”重绘，负面留空（Flux 不需要）；多余手指顽固时先在 Photopea 把怪形状涂掉再重跑** — [Anton Tenitsky（tenitsky.com）](https://tenitsky.com/guides/fix-ai-hands-comfyui/) · 教程/文章 · 许可标注:未标注 · 次要子分类:18.2
- **#1605 手持道具先选“能解释动作的握法”再写接触点：小瓶用掌心托底、随行杯手指环抱杯身或穿过真实把手、按压瓶一手稳住一指按泵头、小配件用拇指与食指捏住合适的边；不必强求五指都可见，被物体挡住才自然；修图只点名出错的那一处关系** — [Panelly（panelly.app）](https://panelly.app/es/blog/hands-holding-products-ai-ads/) · 教程/文章 · 许可标注:未标注 · 次要子分类:13.1
- **#1617 手部动作先给手“一个简单的差事”：放桌上、放腿上、插兜、整只手握一个杯子都容易；摸脸摸头发、十指相扣、拿手机/笔/筷子、比耶比心、手靠近镜头都难；修手时只选中那只手并按“谁的、哪边、在做什么”点名，两次不成就把手挪进口袋或出画** — [Prompt Seen（promptseen.com.co）](https://promptseen.com.co/blog/fix-hands-fingers-ai-photos/) · 实测 · 许可标注:未标注

### 6.6 双人与多人互动(15)

- **#91 Danbooru 双人姿态标签（成年双人）** — [Danbooru Wiki (社区维基，无明确开源许可，仅摘要+短标签)](https://danbooru.donmai.us/wiki_pages/tag_group:posture) · 社区维基 · 许可标注:无明确许可(仅摘要/链接)
- **#262 公主抱实测：bridal carry 会带出婚纱，直接描述动作更干净** — [Kawaii Prompt Lab（Princess Carry Prompts 5 Phrasings）](https://kawaiipromptlab.com/en/tips/princess-carry-prompt-test/) · 实测 · 许可标注:未标注 · 次要子分类:6.8
- **#279 拥抱：写清“谁的手臂绕到哪里”** — [プロンプタ ハグ・抱き合うプロンプト](https://www.prompta.jp/guides/hug-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#281 双人动作十式：并排/对视/背靠背/牵手/摸头等** — [note Carrera Vol.16 二人構図](https://note.com/carrera_ai_lab/n/n2c0bc7d48ede?hl=en) · 实测 · 许可标注:未标注
- **#393 身高差构图模板：并排、仰视/俯视、牵手、拥抱、壁咚、三人排列** — [プロンプタ 身長差プロンプトガイド](https://www.prompta.jp/guides/height-difference-pair-prompt) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#395 双人四块结构：背景 BREAK 人物A BREAK 人物B BREAK 共同动作** — [SeaArt 2人キャラの描き分けプロンプト](https://www.seaart.ai/ja/blog/ai-two-characters-prompt) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.1、15.2
- **#813 高迪碎瓷马赛克 Trencadís：要“碎”不要“格”——不规则的瓷砖和瓷盘碎片（约 1–5 厘米、厚薄不一）顺着弯曲的有机建筑表面铺开，缝宽 2–3 毫米、缝线也不整齐；写清“贴在弯墙/长椅/烟囱上”和地中海午后阳光在釉面上的高光，并排除“印刷图案、重复纹样、CG 感”** — [Andamento.art / IAAC Blog / MeiGen / World Labs MCP](https://andamento.art/gaudi-mosaic-trencadis-modern-interpretations/) · 教程/文章 · 许可标注:未标注
- **#848 身高差构图 6 模板：并排站 standing side by side + full body shot 最稳；仰望/俯视对视、牵手同行侧面、高个拥抱矮个、壁咚 kabe-don、三人 tall/medium/short 横排；脸部特写会让身高差消失，负面加 cropped legs、same height** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/height-difference-illustration-composition-guide) · 教程/文章 · 许可标注:未标注
- **#916 公主抱/牵手的手臂分配：抱的一方 one arm under her knees, one arm behind her back，被抱的一方只写 arms around neck（两边都写会多出一对手臂）；piggyback 与 princess carry 不同时加强；恋人牵手 interlocked fingers 要放在 holding hands 前，画幅用 upper body / cowboy shot 手才不缩成点** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/princess-carry-prompt-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.1、6.5
- **#1276 健全双人图的三层写法：先固定人数（2girls＋multiple girls / duo，放最前）→ 一个关系动作（holding hands 信赖、looking at each other 亲近、back-to-back 搭档、arm around shoulder 友情、head on shoulder 安心）→ 配置与视线（side by side / facing each other / eye contact），用 cowboy shot 或 wide shot 稍微拉远** — [呪文図書館 / りんかイラスト（rinkaillust.com）](https://rinkaillust.com/prompt-library/guide/duo-interaction-tags/) · 实测 · 许可标注:未标注 · 次要子分类:2.1、16.1
- **#1305 双人图别写“爱”这种抽象词，写看得见的关系信号：眼对眼（looking at each other with deep affection）、牵手、共撑一把伞；把干巴巴的 standing together 换成带情绪的动作短语（tender moment / laughing hysterically / crying with joy），模型会改微表情、头部倾斜和姿势张力** — [CanadaTalk.ru](https://canadatalk.ru/articles/2683/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1、7.1
- **#1370 多人合影（2–5 人）按三步写：先选队形（三角形/错落一排/前后两层）→再分角色（中间一位“锚点”，两侧的人身体朝向锚点）→最后只定一个“视线方案”（都看镜头/互相看/都看画外同一点）；像排队就加错落间距与高低差** — [PromptPiece（promptpiece.com）](https://promptpiece.com/posts/portrait/pose_composition_prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3、7.3
- **#1446 双人同框先写“演员表”再写剧情：开头锁“exactly two … both fully visible, no extra people”，用“On the left: …／On the right: …”分句给每人一套不重叠的视觉锚点（发型、配色、轮廓、招牌道具）并点名道具归谁，再单独一句写共同场景；互动从低重叠（并排、走路、对话、看同一物体）起步，拥抱、打斗、跳舞、递东西最后再试；先查身份再查解剖** — [Consistent Character AI（consistentcharacterai.com）](https://consistentcharacterai.com/multiple-character-image-generator) · 教程/文章 · 许可标注:未标注
- **#1500 三人以上合照一加人就崩：每张脸变小、要同时守住多个身份、边缘与后排最先走样；对策是身份句写成复数（every person）、写明人数并从左到右逐人点名、单独一句“所有人看镜头”、肢体互动改成不接触的靠近、只修某一位时按位置点名** — [GlowShot Prompts](https://glowshotprompts.com/blog/ai-group-photo-three-or-more-people-fixes/) · 教程/文章 · 许可标注:未标注 · 次要子分类:16.1
- **#1540 双人情侣照用“主公式”逐槽写：两人都是成人＋姿势或互动（并肩/牵手对视/边走边聊）＋具体表情（浅笑、放松的视线，而不是 romantic）＋服装＋地点＋光＋机位镜头；有参考图时明写“两人身份分开保留、不混合不交换五官”，拥抱和走路要写真实的重心** — [Prompt Locator](https://www.promptlocator.com/blog/boyfriend-girlfriend-prompts) · 教程/文章 · 许可标注:未标注

### 6.7 身体曲线与四肢细节(16)

- **#92 arched back / bent back / contrapposto（身体曲线）** — [Danbooru Wiki (社区维基，无明确开源许可，仅摘要+短标签)](https://danbooru.donmai.us/wiki_pages/arched_back) · 社区维基 · 许可标注:无明确许可(仅摘要/链接)
- **#117 Danbooru 姿势分组：腿位/膝位/足位** — [Danbooru Wiki (社区维基，无明确开源许可，仅摘要+短标签)](https://danbooru.donmai.us/wiki_pages/tag_group:posture) · 社区维基 · 许可标注:无明确许可(仅摘要/链接)
- **#169 避免棒立：contrapposto / knee up / head tilt** — [スタジオ真榊 画像生成プロンプト大辞典（illustrious向け）（身体全体のポーズ）](https://studiomasakaki.com/articles/10051055/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1
- **#631 追拍（panning）与运动模糊：先写“清晰锚点”和“唯一运动方向”，再写模糊机制；背景拉成同一方向的水平条纹、车轮/腿部分模糊、主体躯干清晰、和地面接触要交代** — [PromptAtlas](https://promptatlas.co/prompts/motion-blur-photography-prompt) · 教程/文章 · 许可标注:未标注
- **#862 袜类 legwear 标签：长度从 ankle socks 到 thighhighs（ニーハイ多指及膝/膝下、ニーソ多指过膝）；款式 loose socks、bobby socks、pantyhose、seamed legwear、stirrup legwear、toeless legwear、leg warmers；花色 striped / vertical-striped / argyle / gingham / polka dot / gradient legwear；装饰 lace-trimmed、frilled、ribbon-trimmed、fur-trimmed；不对称 single thighhigh、mismatched legwear；叠穿 thighhighs over pantyhose** — [開発室RIN (rin87.com)](https://rin87.com/sd-legwear-prompt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.1、4.2
- **#873 腿·膝·脚姿势 20 种（Illustrious-XL 实测）：crossed ankles、knee up / knees up、knees apart feet together / knees together feet apart、leg up vs leg lift（后者常用手抬腿）、outstretched leg、standing split、bowlegged pose、holding own legs back，脚趾 plantar flexion、spread toes、toe scrunch；交叉类与手脚缠绕类易崩** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/legs-knees-feet-guide/) · 实测 · 许可标注:未标注 · 次要子分类:6.1
- **#891 站姿 12 种：standing、standing, legs together、legs apart、standing, crossed legs、standing on one leg、contrapposto、tiptoes、heel up、standing, pigeon-toed、t-pose、ghost pose、zombie pose；要直立不动配 straight-on，不写正面角度时抬腿类动作幅度会变大** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/standing-guide/) · 实测 · 许可标注:未标注 · 次要子分类:6.1
- **#892 躯干/头部姿势 12 种：arched back、sway back、leaning forward、twisted torso、cowering、curled up、head tilt（加权放大角度）、head down vs looking down、head back vs looking up、handstand、headstand、looking through own legs** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/body-poses-guide/) · 教程/文章 · 许可标注:未标注 · 次要子分类:7.3
- **#986 袜类与连裤袜词库：长度（ankle socks / crew / knee socks / over-knee socks / thighhighs / ultra-thigh-high socks）、类型（striped sports socks、garter socks、patterned socks: hearts / plaid、footless tights、stirrup leggings = trenka、printed / floral tights、fake garter pantyhose、colored / glossy pantyhose、sheer pantyhose with skin visible underneath）、状态（loose socks slipping down、asymmetrical socks、one sock off、wet socks、torn tights）、动作（putting on socks、taking off socks）** — [で、AIはなんて？ (ai-nante.com)](https://ai-nante.com/socks-tights-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.3
- **#1058 对立式站姿（contrapposto）写法：只有支撑脚落在锁骨窝正下方的铅垂线上，支撑侧髋部抬起、肩线反向倾斜，放松腿膝盖前移、脚尖轻点地；髋线与肩线同向倾斜会变成驼背或歪斜而不是平衡** — [PoseMaker](https://posemaker.org/pose/contrapposto) · 教程/文章 · 许可标注:未标注
- **#1158 坐姿“先定座面”：说明坐的是什么（高凳/矮椅/深沙发、坐前沿还是靠后）、髋与座面接触、脚落在地面还是横档、手放大腿还是扶手，只选一种腿部安排，不要同时写交叉腿和脚踝搭膝** — [AI Pose Changer](https://aiposechanger.net/pose-library/seated-poses) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1、6.2
- **#1171 重心转移站姿（contrapposto）完整提示词：写明哪条腿承重、哪侧胯外推、哪只膝弯、手放哪里，并要求“柔和 S 形而不是直棍”** — [Tutujin Toolbox（app.tutujin.com）](https://app.tutujin.com/en/toolbox/pose-weight-shift) · 教程/文章 · 许可标注:未标注
- **#1201 对立式站姿（contrapposto）写成关系而非形容词：点名哪条腿支撑、哪个膝放松（按人物自身左右）、支撑脚平踩地面、骨盆小倾斜配肩线轻微反向、头先保持正；首张全身露双脚、手离开腰，一次只改一个变量** — [APOB AI Blog（apob.ai）](https://apob.ai/blog/contrapposto-pose-prompts-natural-models/) · 教程/文章 · 许可标注:未标注
- **#1433 鞋穿在脚上的图怎么写：一定要成对且左右镜像、至少一只鞋给完整侧面让鞋跟高度可读；鞋跟高度用厘米并换算成可见尺度（2–5cm 约两指宽、5–8cm 足弓明显抬起、8–11cm 约一掌宽、11cm 以上为极端高跟/厚底）；长裙或另一条腿不能挡住鞋；高跟/平底/运动鞋各有“必须保持”清单** — [CatalogX Blog（catalogx.app）](https://catalogx.app/blog/ai-footwear-model-photos) · 教程/文章 · 许可标注:未标注
- **#1497 姿势提示词从“观众视角”换成“摄影师视角”：五层写法＝场景与光 → 支撑点（重量压在哪）→ 七个身体区域（肩/颈/脸朝向/视线/手/腿/脚尖）→ 用场景代替表情形容词 → 针对性负向约束；再加三技巧：打破对称、写动作中间态、脸与视线分离** — [XiaoHu.AI](https://xiaohu.ai/article/ai-portrait-prompt-logic/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1
- **#1534 靠墙站姿要写清“哪个部位接触墙＋重心在哪条腿＋另一只脚放哪＋两只手各做什么”：左肩轻靠灰泥墙、重心在左腿、右脚前伸、左手插兜、右手垂在身侧拿书，换墙色时保持肩部接触和脚尖清楚可见** — [PromptCraft (luvai.net)](https://prompt.luvai.net/en/prompts/pose-wall-shoulder-rest) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1

### 6.8 姿势原则与稳定技巧(3)

- **#164 姿势标签最多 1~2 个，按“姿势×构图”成套写** — [りんかイラスト ポーズタグまとめ](https://rinkaillust.com/prompt-library/guide/pose-tags/) · 教程/文章 · 许可标注:未标注
- **#263 绕开姿势名的偏见：改写成身体的物理位置** — [Kawaii Prompt Lab（Muscular Woman Princess-Carrying a Man）](https://kawaiipromptlab.com/en/tips/muscular-woman-princess-carry/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.6
- **#303 “coherent anatomy”无效：用具体手位稳定手指** — [Kawaii Prompt Lab coherent anatomy 検証](https://kawaiipromptlab.com/tips/coherent-anatomy-test/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5

## 7 表情眼神(86 条)


### 7.1 基础情绪表情(47)

- **#20 NovelAI V4.5 表情标签热门清单** — [tags.gallery](https://tags.gallery/v4-5/face) · 实测 · 许可标注:未标注
- **#69 n714 表情词库（情绪与笑容细分）** — [GitHub n714/stable-diffusion-prompt-library-zh_CN (MIT)](https://github.com/n714/stable-diffusion-prompt-library-zh_CN) · 仓库 · 许可标注:MIT · 次要子分类:7.2
- **#86 Jio7 分类库：表情类高频词** — [Hugging Face Jio7/danbooru-tags-classified (MIT)](https://huggingface.co/datasets/Jio7/danbooru-tags-classified) · 标签表/词频 · 许可标注:MIT
- **#252 基本表情八类速查：喜/怒/哀/惊/恐/嫌恶/轻蔑/无表情** — [で、AIはなんて？ 表情のプロンプト集（喜怒哀楽から繊細な感情まで）](https://ai-nante.com/ai-illustration-expression-prompts/) · 实测 · 许可标注:未标注
- **#253 细腻情绪：困惑、思考、斜眼与歪头** — [で、AIはなんて？ 表情のプロンプト集（喜怒哀楽から繊細な感情まで）（困惑・戸惑い）](https://ai-nante.com/ai-illustration-expression-prompts/) · 教程/文章 · 许可标注:未标注
- **#300 用耳朵表达情绪：竖耳/伏耳/单耳立起** — [Mitsune 獣耳・しっぽプロンプト一覧（耳の向き）](https://mitsune-ai.com/stable-diffusion-animal-ears-tail-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.5
- **#341 悲伤表情不带泪的阶梯：furrowed brow → wince → sad** — [note.com 悠～ゆう～ 表情のプロンプト（哀）（Illustrious）](https://note.com/yukyu_haruka/n/n9bba17116b47) · 教程/文章 · 许可标注:未标注
- **#344 单眼流泪与擦泪：crying with one eye / tears from one eye / wiping tears** — [iPentec 泣き顔を表現するプロンプト](https://www.ipentec.com/document/ai-image/image-generation-prompt-crying) · 教程/文章 · 许可标注:未标注
- **#345 Illustrious 表情词典：脸红按部位细分 + 标注“没效果”的弱标签** — [Civitai 公开文章 Facial Expression Tags Dictionary for Illustrious XL (无明确许可，仅摘要+短标签)](https://civitai.com/articles/34888/facial-expression-tags-dictionary-for-illustrious-xl) · 实测 · 许可标注:无明确许可(仅摘要/链接)
- **#383 表情 146 个标签实测：28 个三张都不出，先从全中的标签里选** — [freecraftlog 表情プロンプト一覧146種（Illustrious 実測）](https://freecraftlog.com/comfyui-rumina-expression-variations-guide/) · 实测 · 许可标注:未标注 · 次要子分类:7.4
- **#386 表情混在一起时的五步调整 + 带原因的表情短语** — [Mitsune SD 表情・顔パーツ・瞳プロンプト一覧](https://mitsune-ai.com/stable-diffusion-expression-prompts/) · 教程/文章 · 许可标注:未标注
- **#548 角色一致性用“锚点段 + 镜头变量段”两段式：锚点原样复用，只换镜头段；三视图、表情九宫格、换装都套同一格式** — [fal-ai-community/skills character-design prompt patterns（许可未声明）](https://github.com/fal-ai-community/skills/blob/main/skills/character-design/references/prompt-patterns.md) · 教程/文章 · 许可标注:未标注
- **#872 疲惫/困倦/醉态表情 6 种：sleepy、waking up（会自带乱发和“☀”效果符号）、exhausted、squinting、drunk、hangover（变化不明显时加 turn pale）；只想要起床效果符号不要乱发用 squeans，想确保乱发加 messy hair** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/tired-sleepy-drunk-guide/) · 实测 · 许可标注:未标注
- **#886 笑容 20 种（Illustrious-XL 实测）：smile（闭嘴笑）vs grin（露齿）、light smile、giggling、laughing / laughing, tears、stifled laugh、fingersmile、smirk、smug、sad smile、nervous smile、evil smile / evil grin / crazy smile、ojou-sama pose, laughing（高笑）、troll face；happy、excited、sad smile 变化弱时加权到 1.2** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/smile-guide/) · 实测 · 许可标注:未标注 · 次要子分类:7.2
- **#887 愤怒系表情 9 种 + angry 强度对照：annoyed、unamused、pout、sulking、glaring、clenched teeth、anger vein、furious；(angry:0.8)→(angry:1.5) 逐级变凶；spoken anger vein 把 💢 放进对话气泡** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/angry-guide/) · 实测 · 许可标注:未标注
- **#888 恐惧/惊讶系 8 种：surprised、wide-eyed、jaw drop、scared、horrified（弱时加权 1.2）、panicking（加权 1.2 更慌）、turn pale、wavy mouth；配 tears 更自然；gloom (expression) 也会出相近的消沉脸** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/fear-surprise-guide/) · 教程/文章 · 许可标注:未标注
- **#890 冷淡/厌恶系 8 种：disgust、disdain、sneer（弱时加权 1.2）、envy、bored、expressionless、blank stare、empty eyes（绝望的死鱼眼）** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/disgust-guide/) · 教程/文章 · 许可标注:未标注 · 次要子分类:7.4
- **#901 脸部表情总表（Shiitake-Mix 实测）：喜 smug / smirk / evil grin；怒 scowl / frown / v-shaped eyebrows / :t；哀 disappointed / depressed / gloom / sobbing / despair / :c；惊 o_o / wince；脸红分区 light blush / nose blush / ear blush / full-face blush / blush stickers；口形 dot mouth / wavy mouth / diamond mouth / triangle mouth / o3o / :3 / x mouth；false smile、kubrick stare、shaded face** — [開発室RIN (rin87.com)](https://rin87.com/sd-face-prompt/) · 实测 · 许可标注:未标注 · 次要子分类:7.2
- **#955 同一角色 36 表情批量出图：一张角色参考（发型、脸型固定）+ 3×3 网格每格编号、正面直立头像、象牙色背景、每格只写“反应名 + 眼 + 嘴”；表情 GIF（Image 2.6）先写时间线与“保持不变”清单，再写表情从哪到哪** — [Arcloop Handbook](https://arcloop.ai/handbook/en-US/facial-expression-prompt-list) · 实测 · 许可标注:未标注 · 次要子分类:7.4、10.1
- **#979 改图表情预设 5 情绪 × 5 档（由轻到重）：统一前缀“保持人物身份、五官、发型、服装、姿态、构图与光线完全不变，仅将面部表情改为：…”+ 末尾“表情强度：X 五档中的第 N 档”；每档用肌肉动作写（嘴角、眼尾、苹果肌、眉心竖纹、咬肌、鼻翼、眼白露出量、泪痕、头部后仰/后缩）** — [Nomi 提示词库 (nomiaqm.com, 应用 AGPL-3.0)](https://nomiaqm.com/prompts/expressions) · 教程/文章 · 许可标注:AGPL-3.0(仅记链接/要点)
- **#1016 FACS 动作单元写表情：描述肌肉而非情绪词，至少 3 个 AU，单侧不对称更像抓拍** — [Artifio.ai](https://artifio.ai/blog/facs-prompting-guide) · 教程/文章 · 许可标注:未标注
- **#1023 动漫表情词实测（8 个模型）：内在状态词（pensive/wistful/bored/determined）几乎无效，要描述脸在做什么；强度词只有“轻微/极端”两档** — [Ordinary Animator（Alan Kent）](https://ordinaryanimator.com/blog/anime-expression-keywords) · 实测 · 许可标注:未标注
- **#1036 表情提示的“一个情绪词+眉眼口”模板：只留一个主情绪，用眼、嘴、眉三个部件补细节；权重 1.1–1.4 起步、超 1.5 易崩脸；不出表情时按“前移→加权→减负面→换模型”顺序固定 Seed 排查** — [Hakky Handbook](https://book.st-hakky.com/en/data-science/ai-illustration-expression-stabilization-prompt-diffusion-method) · 实测 · 许可标注:未标注
- **#1120 微表情协议：不写情绪名词而写可见的解剖信号（视线落点、眨眼节奏、眉/嘴/下颌张力、呼吸），再加“克制”词压住模型的过度表演，眼睛必须有明确注视目标** — [Henrie Studio](https://henriestudio.com/articles/the_micro_expression_protocol_how_to_direct_authentic_ai_performances.html) · 教程/文章 · 许可标注:未标注
- **#1137 表情不换脸：把提示拆成“固定信息”（发色、眼型、服装、年龄段）和“情绪信息”（眉、眼、嘴、姿势、手势），每格只换情绪信息；一格只写一种情绪，配 2–3 个可见线索** — [나다운클래스 Blog](https://nadaunclass.com/blog/%ec%ba%90%eb%a6%ad%ed%84%b0-%ea%b0%90%ec%a0%95-%ed%91%9c%ed%98%84-5%eb%8b%a8%ea%b3%84-ai-%ea%b7%b8%eb%a6%bc%ec%b1%85/) · 教程/文章 · 许可标注:未标注
- **#1151 表情按“真实的面部肌肉怎么动”写而不是贴情绪名词：每种情绪给 2–3 个可见信号（眼、眉、口/下颌、头部方向），如轻蔑是唯一不对称的表情、苦乐参半是“笑着但眼里有泪”** — [Vibeboard (whatsthisvibe.com)](https://whatsthisvibe.com/expression/) · 教程/文章 · 许可标注:未标注 · 次要子分类:7.2
- **#1163 不要写情绪名，写身体在做什么：“下颌紧咬、手插进头发、视线避开镜头”胜过 angry；十个可直接用的“情绪前一秒/后一秒”表情配方与七段式公式** — [The AI Tribe Mag（theaitribe.com）](https://theaitribe.com/en/mag/direct-emotion) · 教程/文章 · 许可标注:未标注
- **#1190 微表情按 FACS 动作单元写：AU1/AU4/AU6/AU12/AU15/AU17 等肌肉动作替代 happy/sad 标签；“基础情绪+矛盾情绪+情境修饰”三层叠加，并用 beginning/fading 写情绪处于哪一刻** — [SelfieLab Blog（selfielabstudio.com）](https://selfielabstudio.com/blog/master-micro-expression-prompts-for-ai-portrait-emotions-20260126) · 教程/文章 · 许可标注:未标注
- **#1208 表情按部位拆写：眼（视线方向、眼睑开合、眼里有没有情绪）、眉（皱/松/抬/单侧抬）、嘴（嘴角、抿、微张、闭口笑）、整体肌肉张力；并用叙事语境与光线方向决定同一表情被怎么读** — [Floniks Learn（floniks.com）](https://floniks.com/learn/prompting/facial-expression-and-emotion-prompts) · 教程/文章 · 许可标注:未标注
- **#1232 表情写“看得见的肌肉动作”而不是情绪形容词：分别写视线方向、眼睑开合、眉的张力、嘴唇闭合、头部角度；视线方向与头部朝向分开写；眼睛作为第一焦点，写清角膜缘环、虹膜深度、下眼睑湿润边和与主光一致的眼神光** — [UNIP（unip.dev，@IamEmily2050）](https://unip.dev/posts/human-portrait-director/) · 教程/文章 · 许可标注:未标注
- **#1252 表情别拆眉眼嘴，改写“事件＋感受＋情绪指向谁”；复合情绪写“事件＋主情绪＋次情绪＋为什么要掩饰/表现＋外在表现＋没藏住的痕迹”，只留一两处可见细节，并声明事件只用于解释表情、保持原人物场景构图** — [觉醒AI知识库（jxxy.net，原文 @nanyuan0412）](https://www.jxxy.net/ai/articles/ai-emoji-prompt-guide/) · 实测 · 许可标注:未标注
- **#1299 表情演技分三层写：情绪的具体肌肉词（wry smile、clenched jaw、biting lower lip）＋眼神落点与眼睛质感（looking off-camera with a longing expression、glistening eyes、catchlight）＋“过程式”转折（starting with a stoic face, then breaking into a warm smile）；矛盾情绪用细节桥接而不是并列形容词** — [方格子 vocus（vocus.cc，EC3，繁中）](https://vocus.cc/article/6a6f2eedfd897800019f2424) · 教程/文章 · 许可标注:未标注
- **#1332 年纪写“数字＋按年代挑的可见变化＋保留清单”：30 多岁只加淡笑纹、50 多岁鬓角灰与额纹、70 多岁白发鱼尾纹老年斑、90 多岁深褶薄皮稀发；别用 old/tired/ancient 这类会改表情或变怪的词，也别写 perfect skin** — [PicassoIA Blog（blog.picassoia.com）](https://blog.picassoia.com/ai-age-progression-prompt-examples-photos-baby-child-aging) · 教程/文章 · 许可标注:未标注 · 次要子分类:7.2、19.1
- **#1346 “微表情”让肖像像真人：别写一串情绪形容词，只选一个主情绪＋一个辅助特质，再用眼、眉、嘴、颊的物理状态写出来；保留一点不对称；信任、温暖、魅力三种表情各有配方；系列图先定基准表情，每次只改一两处** — [Selfie AI Blog（selfieai.me）](https://selfieai.me/blog/ai-selfies--facial-expressions-why-micro-emotions-make-portraits-feel-real-and-how-to-capture-them) · 教程/文章 · 许可标注:未标注
- **#1362 “看向某物”实测：只写“看着向日葵”会连脸的朝向、姿势一起改；写“目光投向向日葵”甚至让人物伸手去够；写“一边凝视向日葵一边开心地微笑”＝看什么＋怎么看＋什么情绪三件齐全最稳** — [カツオの好きなこと研究所（natsukatsuo.hatenablog.com）](https://natsukatsuo.hatenablog.com/entry/2026/09/24/200000) · 实测 · 许可标注:未标注 · 次要子分类:7.2、7.3
- **#1378 人像“默认脸”问题：不填的槽位会被同一套默认值补上——表情默认是闭口浅笑、视线默认直视镜头；smiling/confident/mysterious 这类抽象词几乎无效，要按肌肉几何写（眉微蹙、一侧嘴角更高、双唇微张像说到一半）；视线写去处、再写眼中反光形状，大笑露齿最容易崩** — [Prompt Larder（promptlarder.com）](https://promptlarder.com/blog/ai-portrait-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:7.2、7.3
- **#1390 AI 人像都挂着同一个“礼貌微笑”（睁眼、闭唇、嘴角上扬约四度）：写“emotional portrait”或“laughing”只会得到平均值；要写肌肉在做什么——真笑是眼周收缩挤出鱼尾纹（Duchenne smile），写 eyes crinkled shut、scrunched nose、visible teeth、natural asymmetry；beautiful/flawless、同时堆多种情绪、平光都会把表情拉回平均** — [mypromt（mypromt.com）](https://mypromt.com/blog/ai-portrait-prompts-for-real-emotion-not-a-polite-smile) · 实测 · 许可标注:未标注
- **#1410 角色表情表：每种情绪都写“眉、眼、嘴各在做什么”而不是只写情绪名（只写 happy/shy 时模型往往只动嘴）；一张 2×3 表情表比逐张编辑更生动、成本约 1/6，但逐张从原图编辑能精确控制强度、单独修；连锁编辑会累积漂移，永远从中性原图出发；用痣、发夹这类“锚点细节”逐格核对** — [Generative AI Publication](https://www.generativeaipub.com/p/ai-character-expression-sheets-one) · 实测 · 许可标注:未标注
- **#1442 头部角度、视线、表情要分三件事写：“looking to the side”管眼睛方向，“relaxed, attentive expression”管脸，“thoughtful person”这种性格词看不见，应换成看得见的表情（restrained smile、brows slightly raised）、手势或场景；正式照“稳站姿+直视+收住的表情”，抓拍照“打断的手势+身体微转+变化中的视线+进行中的表情”，二选一不要混** — [Wervina（wervina.com）](https://www.wervina.com/describe-person-ai-image-prompt) · 教程/文章 · 许可标注:未标注
- **#1458 表情不要写一个情绪词，要拆成“嘴（笑的程度）—眼（视线与眼角）—眉—头部角度”四格再按这个顺序连成一句；笑分 1–5 级，商用人像先用 2–3 级（闭嘴浅笑/微露上齿、眼角轻弯），4–5 级露齿大笑最容易牙齿数量错乱、单眼闭合；视线左右要写“画面左/右”而不是人物左右** — [식스원 SIXONE（sixonebiz.com）](https://sixonebiz.com/blog/expression-prompts) · 教程/文章 · 许可标注:未标注
- **#1506 情绪词分四层选：面部表情（肌肉级，如 smirking、quivering lip）、内在情绪（会连带姿态与光，如 melancholic 常压暗光线）、肢体语言（脸小的远景里靠它读情绪）、场景氛围（作用在整个画面）；原则是“一个表情＋一个情绪”，远景改用肢体语言词** — [Artificial Lexicon](https://www.artificiallexicon.com/prompt-words/emotions.html) · 教程/文章 · 许可标注:未标注
- **#1522 表情按“情绪→看得见的动作→强度→场景”四步写，只挑一两处五官动作：强度用成对的弱/强词控制（gentle smile/broad smile、subdued sadness/tearful、mild surprise/wide-eyed、slight blush/visibly embarrassed）；改表情时构图和画风词一字不动、一次只调一处** — [AIラボ（あいラボコミュニティ）](https://ai-labo-ai.com/%e7%94%bb%e5%83%8f%e7%94%9f%e6%88%90ai%e3%81%ae%e8%a1%a8%e6%83%85%e3%83%bb%e6%84%9f%e6%83%85%e3%82%92%e6%8c%87%e5%ae%9a%e3%81%99%e3%82%8b%e5%91%aa%e6%96%87%e4%be%8b%ef%bd%9c%e8%87%aa%e7%84%b6%e3%81%aa/) · 实测 · 许可标注:未标注 · 次要子分类:7.2
- **#1546 细微表情先“保护脸”再加情绪：把脸宽、下颌、眼距、鼻形、嘴宽、发际线写成固定的身份块，表情只动一两个区域，按四级阶梯往上加（0 级中性→1 级只动眼或眉→2 级眼＋闭口嘴→3 级眼＋颊＋嘴），别一句 look happy** — [Pippit](https://www.pippit.ai/blog/subtle-facial-expression-prompts) · 教程/文章 · 许可标注:未标注
- **#1578 情绪特写别写“她非常恐惧、尖叫”：把表情写成一条链——触发点→眉眼嘴角→视线→最终状态，首帧用中性偏困惑而不是一上来就是终态，只写 2–3 个面部变化（眉头收紧、眼睛微睁、嘴唇轻抿），头部基本不动，并在负面里排除夸张表情和脸型变化** — [AI 短剧指南（guide.aimotionstudio.app）](https://guide.aimotionstudio.app/cases/techniques/emotional-closeup) · 实测 · 许可标注:未标注 · 次要子分类:7.4
- **#1610 表情公式“[人物]＋[表情名]＋[眼睛：看哪里、睁多大]＋[眉]＋[嘴]＋[头与手]＋[光与镜头]”逐项写：眼神承担大部分情绪；眨眼要写明哪只眼闭、翻白眼要写虹膜朝哪，单侧小变化模型最容易漏；脸太小表情就丢，用近景** — [OpenArt Blog（openart.ai）](https://openart.ai/de/blog/midjourney-prompts-for-facial-expression/) · 教程/文章 · 许可标注:未标注
- **#1642 表情先写“情绪节拍＋强度”再拆五官：说明刚发生了什么、角色想流露还是掩饰，选低/中/高强度，再分别写内眉、眼睑开合、视线落点、嘴角与张口、下颌和头部动作；强度不是越高越清楚，过强会漫画化、改变脸型和年龄感** — [Anime Maker（anime-maker.com）](https://anime-maker.com/anime-expression-changer) · 教程/文章 · 许可标注:未标注
- **#1658 表情标签按“眉＋眼＋嘴”的具体形态选，而不是只写情绪名：v-shaped eyebrows、raised eyebrow、furrowed brow、constricted pupils、kubrick stare、parted lips、light smile、sad smile、smirk、pout 等可组合出更细的表情** — [소중하루 티스토리（oopaque.tistory.com）](https://oopaque.tistory.com/376) · 教程/文章 · 许可标注:未标注

### 7.2 笑容与害羞红晕(8)

- **#21 害羞红晕强度分级** — [マヨナカログ（搜索摘要）](https://mayonaka-blog.com/novelai-facial-expression/) · 教程/文章 · 许可标注:未标注
- **#254 笑容强度阶梯：嘴角→露齿→身体动起来** — [で、AIはなんて？ 笑う・笑顔の表情プロンプト集](https://ai-nante.com/smile-prompts/) · 教程/文章 · 许可标注:未标注
- **#342 泪的种类：streaming tears / crying smile / crying with eyes open / 彩色泪** — [note.com 悠～ゆう～ 表情のプロンプト（哀）（Illustrious）](https://note.com/yukyu_haruka/n/n9bba17116b47) · 实测 · 许可标注:未标注 · 次要子分类:7.4
- **#384 害羞脸拆成眉、眼、口三部分来调** — [AIキャラ生成ラボ 恥ずかしそうな表情](https://aitool.meinashi.info/stable-diffusion-embarrassed-expression/) · 教程/文章 · 许可标注:未标注
- **#1283 表情写“变化中的时间点”而不是表情名：a split second before / caught halfway / mid-motion，并让眼和嘴处在不同时间点（憋笑眼先笑、开口前嘴先动、被发现时嘴迎上来眼睛退开）** — [Kalsentic（blog.kalsenlim.com，韩语）](https://blog.kalsenlim.com/living-expression-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:7.1、7.4
- **#1562 克制表情按“关键动作＋要避免”写：微笑要嘴角小幅上扬并带动下眼睑和面颊（不只动嘴）；压住的怒意落在下颌、闭合牙关和沉下来的目光；忍住的伤心是视线下垂、嘴角微沉、眼眶湿润；震惊是上眼睑抬起、眉微扬、嘴唇微启，均写明不龇牙不瞪眼** — [帧省（zhenshengai.cn）](https://www.zhenshengai.cn/guide/facial-expression-prompts) · 实测 · 许可标注:未标注 · 次要子分类:7.1、7.3
- **#1594 表情词写成“感情种类＋程度与细微差别”：微笑、眨眼、惊讶、睡脸模型较稳，哭、怒、害羞要组合目光与嘴角来补（embarrassed expression＋blushing cheeks＋averted gaze＋slight smile）；表情词放提示词前中段，一次只定一种表情，再用氛围词（dreamy look、lonely smile）和“台词感”词组加深层次** — [イマジネーションAIスタジオWEB（imgaist.com）](https://www.imgaist.com/illustrationclass02/) · 教程/文章 · 许可标注:未标注
- **#1626 表情指示四要素“场面与情绪原因＋2～3个外观线索（眉/目/口）＋视线与姿势＋要避免的表情”：笑脸分害羞笑/安心笑/体贴笑，困扰脸分犹豫/歉意/焦急；修正时用肯定句写“改成什么”，并分开“要变的部位”和“要保持的外貌”** — [MangaNow Media（media.manganow.ai）](https://media.manganow.ai/ai-manga-howto/ai-manga-expression-instruction-script-examples/) · 教程/文章 · 许可标注:未标注 · 次要子分类:7.1

### 7.3 视线方向(14)

- **#10 视线标签：looking at viewer / away / back / eye contact** — [LULINAworks 构图词典](https://lulinaworks.com/dictionary/composition) · 教程/文章 · 许可标注:未标注
- **#14 视线与视点细分（含 looking afar / looking ahead）** — [ゲーム開発65535](https://gamedev65535.com/entry/prompot_position/) · 教程/文章 · 许可标注:未标注
- **#67 n714 视线方向词库** — [GitHub n714/stable-diffusion-prompt-library-zh_CN (MIT)](https://github.com/n714/stable-diffusion-prompt-library-zh_CN) · 仓库 · 许可标注:MIT
- **#170 视线细分：sideways glance / averting eyes / looking up at viewer** — [スタジオ真榊 画像生成プロンプト大辞典（illustrious向け）（視線）](https://studiomasakaki.com/articles/10051055/) · 教程/文章 · 许可标注:未标注
- **#871 视线 9 种：looking at viewer、looking away、looking to the side、looking afar、looking up、looking down、looking back、sideways glance（流し目）、upturned eyes（上目遣い）；大幅仰头用 head back、低头用 head down 更准；上目遣い 侧身时容易失效，配 front view** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/gaze-guide/) · 教程/文章 · 许可标注:未标注
- **#876 180 度轴线规则 180-degree rule：在两人之间（或人物行进路线上）画一条线，所有机位都在同一侧——左边的人永远在画左看向右、右边的人在画右看向左，视线跨镜头相接；跨线会让两人像换了座位。只在多张/多镜头时体现，适合连续分镜和双人对话图** — [Director's Lookbook](https://directorslookbook.app/look/180-degree-rule/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#969 面部描述拆四层、每层只写一句：脸型（写轮廓：鹅蛋脸、脸颊线条柔和）→ 五官（写形状与相对位置，一次最多锁两处：眼距略宽、高鼻梁）→ 表情（写动作幅度 + 指定视线：双唇轻抿、嘴角微扬、看向镜头外）→ 肤质收尾（真实皮肤质感、自然光泽，可补细微毛孔可见；别写“毛孔清晰”“皮肤细腻/吹弹可破”）；面部可用率约 20%→70%** — [FlowPix AI 提示词工程](https://www.flowpixai.com/prompt-engineering/mttaiipx.html) · 教程/文章 · 许可标注:未标注
- **#1082 视线与表情分轴写：先写最稳定的视线方向（looking at viewer / looking away / looking back / looking to the side / looking ahead），再写表情（smile, blush），情绪化的“故意避开视线”用 averting eyes 而非 looking away** — [PROMPT ABYSS](https://promptabyss.com/gaze-reaction-prompt-master-guide/) · 教程/文章 · 许可标注:未标注
- **#1106 视线词实测（ANIMA）：looking away / looking down / looking up 用「标签＋同义句」成组写效果明确，且常连头部方向一起转；looking at viewer 因为基线本来就看镜头，测不出增量** — [はねラボ (hane-lab)](https://hane-lab.com/en/testing-4-gaze-words/) · 实测 · 许可标注:未标注
- **#1180 朝向与视线控制：looking at viewer / profile view / looking away 三档 + 眼部细节（eyes looking up/down、eyes closed）+ 情境补语；画面左右按图像方向理解；用负面排除相反朝向** — [Toxigon（toxigon.com）](https://toxigon.com/stable-diffusion-prompt-facing-direction) · 教程/文章 · 许可标注:未标注
- **#1474 眼神光与视线两件事分开控：要“无神/发呆”得正反一起压（正面 no eye highlights, dull eyes, matte eyes；负面 catchlight, sparkle, eye highlights, reflection），要“有神”把一两个高光词放前面别堆十几个；对视用 looking at viewer（别写 looking at camera 会画出相机），负面压 looking away 等；眼型词（垂眼、吊眼、三白眼）改的是印象不是视线** — [Stable Diffusion中文网（stablediffusion-cn.com）](https://www.stablediffusion-cn.com/aist/26475.html) · 教程/文章 · 许可标注:未标注
- **#1490 眼睛按“形状/颜色/睫毛妆/视线”四项挑着写；上目遣い要从机位写（略高机位＋收下巴＋抬眼看镜头），横目写“脸朝镜头、只有眼睛瞥向一侧”；眼睛无神就写光如何进眼；横幅大脸特写易出“脸横倒”，改竖幅或加 upright head** — [AI FREAK](https://www.prompt-freak.com/articles/eye-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.1、7.4
- **#1530 视线拆成三件分开写：脸朝哪（face turned to the right）、瞳孔看哪（eyes looking to the left）、看的是什么（looking at an arriving train）；要横目就把脸固定正面只转眼，要移开视线就一定给一个具体的“看向对象”** — [AnyGen](https://www.anygen.io/showcase/shisen-puronputo/index.html) · 实测 · 许可标注:未标注
- **#1556 双人对话分镜用“先总后分”：先出一张两人同框的主镜头（master/two-shot）定下谁坐左谁坐右、距离和中间道具，再出各自单人镜头；机位都留在两人连线的同一侧（180 度规则），视线写成“看向画面右侧/左侧”而不是“看另一边”** — [Astorie](https://astorie.ai/blog/shot-reverse-shot) · 教程/文章 · 许可标注:未标注

### 7.4 眼部标签(17)

- **#180 眼部标签四层：颜色→眼形→状态→视线** — [りんかイラスト Eye Tags Guide](https://rinkaillust.com/prompt-library/guide/eye-tags/?lang=en) · 教程/文章 · 许可标注:未标注
- **#181 Illustrious 眼部标签实测 23 个** — [SirenRender Prompt Library（眼部）](https://prompts.sirenrender.com/illustrious/eye-prompts/) · 实测 · 许可标注:未标注
- **#182 异色瞳写法：heterochromia + 两个瞳色** — [Promgrammer Hair & Eye Tags Guide](https://www.promgrammer.com/en/guides/character-hair-eyes) · 实测 · 许可标注:未标注
- **#183 NovelAI 文档：特殊瞳孔与“防异色瞳”** — [NovelAI Documentation（Eyes）](https://docs.novelai.net/en/image/tutorial-charactercreation/) · 教程/文章 · 许可标注:未标注
- **#385 ジト目 jitome：多数新模型能出，旧模型会偏 Q 版** — [iPentec ジト目を表現するプロンプト](https://www.ipentec.com/document/ai-image/image-generation-prompt-jitome) · 实测 · 许可标注:未标注
- **#772 木雕浮雕（wood relief carving）：要像“一块木头雕出来的”，关键是木纹连续穿过背景和凸起的形体、分出三层清楚的深度、大面积用宽圆凿刀面、细 V 形刀痕只留给焦点（眼睛、叶脉），高点打磨圆润，配掠射光；避免烙画线、激光般完美的槽和塑料光泽** — [PromptAtlas / woodcarvingbasics / Carveco](https://promptatlas.co/prompts/wood-carving-prompt) · 实测 · 许可标注:未标注
- **#842 表情分件：眼·眉·口 20 种（Illustrious-XL 实测）——closed eyes / one eye closed / half-closed eyes / uneven eyes / @ @ / > <；furrowed brow、raised eyebrow、raised inner eyebrows；parted lips、spread lips、pursed lips、puckered lips、biting own lip。写眼形标签时要删掉 ○○ eyes 瞳色词，否则会打架** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/facial-expression-parts-guide/) · 实测 · 许可标注:未标注
- **#889 紧张/认真系 8 种：nervous、nervous sweating（冷汗）、flustered、averting eyes、serious、determined、thinking（加 thought bubble 出思考气泡）、skeptical（加权越高眼越眯、越怀疑）** — [イラ裏レシピ (iraura.net)](https://iraura.net/situation/nervous-serious-guide/) · 教程/文章 · 许可标注:未标注 · 次要子分类:7.3、15.2
- **#902 眼部总表：视线 looking at phone / looking at hands / looking over eyewear / upturned eyes；眼形 tsurime / tareme / jitome / sanpaku / narrowed eyes / half-closed eye / u_u；瞳孔 slit / ringed / spiral-only / star-shaped / x-shaped / flower-shaped / diamond-shaped / cross-shaped pupils；状态 glowing eyes、sparkling eyes、eye reflection、empty eyes、no pupils；遮挡 hat over eyes / bandage over one eye / eyepatch / medical eyepatch；aegyo sal、long eyelashes** — [開発室RIN (rin87.com)](https://rin87.com/sd-eyes-prompt/) · 教程/文章 · 许可标注:未标注
- **#947 写实人像“五官微结构”逐项描述法（OpenNana GPT-Image 图库）：脸型（slightly narrow oval, restrained cheekbones, slender jawline, small but not too pointed chin）→ 眼（horizontally elongated, sharp inner corners, slightly upturned outer corners, clear double eyelids）→ 鼻（slender straight bridge, small tip, narrow nostrils）→ 唇（soft upper lip peak, rounded lower lip volume, slightly parted）→ 画面内位置（near shoulder at bottom left, face turns back into three-quarter profile）** — [OpenNana Awesome Prompt Gallery](https://opennana.com/awesome-prompt-gallery/realistic-chinese-classical-beauty-makeup-photography) · 教程/文章 · 许可标注:未标注
- **#991 眼部 Danbooru 标签全表：瞳色/瞳孔色（gradient eyes、two-tone eyes、heterochromia、aqua pupils…）、瞳孔形（butterfly / cat / clover / cross / crosshair / diamond / flower / heart / lightning bolt / skull / snowflake / star / x-shaped pupils、slit pupils、constricted / dilated pupils、halation pupils、clock eyes、extra / mismatched pupils）、巩膜（black / blue / red sclera、no sclera）、眼形（jitome 半眼、tareme 下垂眼、tsurime 吊眼、sanpaku 三白眼、half-closed、narrowed、sparkling、empty eyes）、视线（averting eyes、sideways glance、looking afar、rolling eyes）、妆与遮挡（bags under eyes、eyeliner、eyes visible through hair、eyepatch）** — [aiaicreate](https://aiaicreate.com/sd-prompt-eyes-eyebrows/) · 教程/文章 · 许可标注:未标注
- **#1046 动漫眼睛的四层写法：上睫毛线与眼白阴影 → 双色渐变虹膜 → 瞳孔图形（星形、同心环、竖瞳）→ 多个眼神光与沿虹膜下缘的月牙副高光；斗鸡眼/死鱼眼分别用 symmetrical gaze direction 与 glossy catchlights 修** — [AnimeGirl.vip Blog](https://animegirl.vip/blog/anime-eye-reflection-and-iris-shading-guide) · 教程/文章 · 许可标注:未标注
- **#1059 视线与手部小信号：手要“有事做”（叉腰、插兜、捧杯、松抱臂），视线要配合动作——身体转开而眼睛看镜头形成被抓拍感；直视镜头=自信投入，望远方=怅然电影感，闭眼仰头=平静** — [RealAIGirls](https://www.realaigirls.com/0627-ai-art-posing-body-language-dynamic-natural-figures-guide.html) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3、7.3
- **#1268 目线和脸的朝向是两回事：只想动眼睛就把头部角度一起写；上目遣い写 looking up 会变成整张脸仰望天空，要配 head slightly lowered；回头写 glancing back 不够就补 over her shoulder；眼部按「眼形＋目线＋瞳色＋瞳孔高光＋情绪」五要素顺序组** — [SeaArt 日本語ブログ（seaart.ai）](https://www.seaart.ai/ja/blog/ai-eye-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:7.3
- **#1316 眼神接触要写“几何关系”而不是写感觉：pupils aligned with the camera axis / no lateral drift；一定要写眼神光并指明位置（10 点钟方向、窗形矩形、烛火小椭圆），再按机位写视线（低机位让人物微微低头看镜头＝压迫感）** — [PicassoIA 博客（blog.picassoia.com）](https://blog.picassoia.com/5-prompt-tips-for-better-eye-contact-in-ai-art) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3、7.3
- **#1394 眼睛“活不活”取决于三处细节：眼神光、虹膜纹理层次、瞳孔与虹膜的交界；眼神光写“小而清晰、位于瞳孔斜上方一侧”并点名光源方向，必须与主光方向一致；虹膜写自然纹理而不是单一平涂色，别写 ultra-sharp（会变成玻璃珠瞳孔、年轮式虹膜）** — [AI Art Spell（image.aiartspell.art）](https://image.aiartspell.art/blog/portrait-eyes-detail/) · 教程/文章 · 许可标注:未标注
- **#1426 写实“哭过/正在落泪”的眼部写法要克制：湿睫毛＋泛光的眼睛＋一道沿脸颊的自然泪痕、视线略低；“哭过后”再加眼白细微泛红、眼睑边缘微肿发粉、鼻尖泛红、睫毛湿成簇——并点名排除发光红眼、恐怖效果、过粗血丝和卡通大泪滴** — [EditsPrompts](https://editsprompts.com/eyes-prompt-chatgpt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:7.1、7.3

## 8 风格胶片(101 条)


### 8.1 画风与媒介(44)

- **#73 n714 起手提示词：Photo/Lineart/CG/画质词** — [GitHub n714/stable-diffusion-prompt-library-zh_CN (MIT)](https://github.com/n714/stable-diffusion-prompt-library-zh_CN) · 仓库 · 许可标注:MIT · 次要子分类:18.1
- **#88 Jio7 分类库：年代/画风 (style) 标签** — [Hugging Face Jio7/danbooru-tags-classified (MIT)](https://huggingface.co/datasets/Jio7/danbooru-tags-classified) · 标签表/词频 · 许可标注:MIT
- **#137 Illustrious 画风标签实测：多数媒介词无效** — [SirenRender Prompt Library](https://prompts.sirenrender.com/illustrious/style-prompts/) · 实测 · 许可标注:未标注 · 次要子分类:17.2
- **#256 表现风格五种 + 补助词搭配（Illustrious 同种子对比）** — [note ねこや@AI絵師（塗りと雰囲気 表現スタイル比較5選）](https://note.com/asd_edu/n/n4d4446c8eb76) · 实测 · 许可标注:未标注
- **#257 和风与水墨画风词：sumi-e / ink painting / wabisabi / ethereal** — [Civitai よく使うプロンプト集(illustrious)（スタイル指定）](https://civitai.com/articles/13696/illustrious-favorite-prompts) · 教程/文章 · 许可标注:未标注
- **#350 NovelAI 文档：媒介标签与画派标签** — [NovelAI Docs (官方文档，版权保留，仅摘要+短标签)](https://docs.novelai.net/en/image/tutorial-artstyles/) · 官方文档 · 许可标注:官方文档版权保留(仅摘要)
- **#351 Illustrious 画风标签坑：anime screencap 改名、pixel art 需 LoRA、chibi 会复制人** — [Civitai 公开文章 Common style tags (Illustrious/Anima) (无明确许可，仅摘要+短标签)](https://civitai.com/articles/25464/common-style-tags-recognized-by-illustrious-anima-and-other-danbooru-based-models) · 教程/文章 · 许可标注:无明确许可(仅摘要/链接) · 次要子分类:17.2、17.4
- **#410 火焰写实化的副作用：加 3d 火变真，但人物画风也一起变写实** — [iPentec 炎の効果を表現するプロンプト](https://www.ipentec.com/document/ai-image/image-generation-prompt-fire-effect) · 实测 · 许可标注:未标注
- **#411 不改画风加火焰：先出图，再用 nano banana / Qwen Image Edit 指令编辑** — [iPentec 炎を表現する画像を生成する（nano banana / Qwen Image Edit）](https://www.ipentec.com/document/ai-image/image-generation-fire-effect) · 教程/文章 · 许可标注:未标注
- **#451 巨大机器人三个关键词：super fine concept art、hard surface、hawken** — [くろくまそふと かっこいいメカやロボットを生成する方法](https://kurokumasoft.com/2023/05/16/stable-diffusion-mechs/) · 实测 · 许可标注:未标注
- **#478 不用 LoRA 改画风的词表实测：impasto 比 oil painting 强、line art 需加权、加 style 更易生效** — [sorenuts 【LoRAなしで】画風を変えるプロンプト一覧](https://sorenuts.jp/3602/) · 实测 · 许可标注:未标注
- **#490 商务用等角插画：列举出场要素、加“无五官、无黑线、无阴影、无写实质感”约束保持统一画风** — [アイスタイル・木村 アイソメトリック・イラストをビジネスで使おう（note）](https://note.com/istyle7/n/n7bc315cc575b) · 教程/文章 · 许可标注:未标注
- **#497 黏土定格动画风：写“手作证据”——指纹纹路、拇指凹痕、工具痕、接缝、哑光蜡感，而不是 clay style** — [Miraflow 22 AI Claymation Prompts](https://miraflow.ai/blog/ai-claymation-prompts-clay-stop-motion-images-videos-2026) · 教程/文章 · 许可标注:未标注
- **#564 Runway Gen-4 Image 官方风格关键词集：Glitchcore、Dreamy、Lo-Fi 80 年代日本杂志、Vaporwave、Modern、Horror** — [Runway Help Center: Gen-4 Image Prompting Guide](https://help.runwayml.com/hc/en-us/articles/35694045317139-Gen-4-Image-Prompting-Guide) · 实测 · 许可标注:未标注 · 次要子分类:8.3
- **#590 波普艺术：Ben-Day 网点必须放大到一眼可见，粗黑描边 + 平涂红黄蓝 + 主体后面一块纯色；细网点只会像普通印刷** — [Visual Sandbox: Pop Art](https://visualsandbox.com/techniques/print/art-movements/pop-art/) · 教程/文章 · 许可标注:未标注
- **#594 工笔画（gongbi）：细而匀的线描 + 多层薄敷矿物色 + 绢本；不要写成“水墨画”，二者一紧一松** — [DogPrompt: Gongbi 工笔画](https://dogprompt.com/dictionary/chinese-art-styles/gongbi/) · 教程/文章 · 许可标注:未标注
- **#597 Frutiger Aero：自然 + 友好的圆润科技 + 光泽半透明材质，蓝绿高饱和、明亮日光；一个主角物件、干净地平线，别画真实系统界面** — [PromptAtlas: Frutiger Aero Aesthetic Prompt](https://promptatlas.co/prompts/frutiger-aero-aesthetic-prompt) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.4
- **#613 折纸（origami）：一张纸折成——可见折痕与多面体平面、正面彩色而边缘露出白色背面、柔和方向光让每道折都有影子；不是低多边形 3D，也不是剪纸拼贴** — [Director's Lookbook](https://directorslookbook.app/look/origami-fold/) · 教程/文章 · 许可标注:未标注
- **#674 WPA 1930 年代丝网海报：3–5 色、纸白当最亮值、动物山川简化成单色剪影、地平线放下三分之一、天空占上方；渐变要么没有要么是粗网点** — [VideoCue / Director's Lookbook](https://videocue.io/looks/wpa-poster-1930s-flat) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3、2.4
- **#682 90 年代赛璐珞动画风：关键是“扁平角色 + 有笔触的手绘背景”的反差——角色两调平涂、阴影硬边，头发大块加一条白色高光带，水粉背景，颗粒铺满全画面，4:3** — [Konyomi](https://konyomi.com/styles/90s-anime-style) · 实测 · 许可标注:未标注 · 次要子分类:8.3
- **#683 动画风要先选“年代与制作档次”：单写 anime 会把 TV 动画、剧场版、80 年代 OVA 平均成最平的一种；赛璐珞要写“硬的明暗交界线 + 固定色调数”，并把角色和背景分开描述** — [TaleCrafters](https://talecrafters.studio/supply-drop/animation-prompting) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.7
- **#707 孟菲斯设计（Memphis，1980s 米兰）：颜色要“故意撞色”、图形要散乱不对齐；模型默认会给出配色和谐、对称摆放的普通 80 年代复古** — [Visual Sandbox / Director's Lookbook](https://visualsandbox.com/techniques/print/design-movements/memphis/) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.4
- **#710 彩色铅笔画：写“定向排线 + 纸纹从笔触间露出 + 压光（burnish）混色 + 暗部细排线”；最常被误画成蜡笔或数码喷枪** — [Director's Lookbook](https://directorslookbook.app/look/coloured-pencil/) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.2
- **#717 构成主义海报（Russian Constructivism）：只用红、黑、奶油三色，所有元素沿一条约 30° 的强对角线走，人物做高反差黑白照片拼贴、背景是平涂几何；别写成“星星拳头”式泛复古宣传画** — [Director's Lookbook / Pokanop / PromptAtlas](https://directorslookbook.app/look/constructivism/) · 教程/文章 · 许可标注:未标注
- **#718 瑞士国际主义风格（Swiss Style）：严格模数网格、左对齐右侧参差的无衬线字三种字号、黑白加一个平涂强调色，留出约三分之一空白；模型最常犯的错是居中排字和加装饰** — [Visual Sandbox / The Cascade Hub / Design for AI](https://visualsandbox.com/techniques/print/design-movements/swiss-style/) · 教程/文章 · 许可标注:未标注
- **#719 克里姆特金箔风（Klimt / 维也纳分离派）：脸和手写实、周围全是平面装饰；金色要写成“镶嵌小块 + 金属箔片”而不是黄色，并分区控制花纹密度（皮肤最少、衣服中等、背景最多）** — [Russell Collection / Media.io / Filmora](https://russell-collection.com/how-to-paint-like-klimt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.3、8.4
- **#728 City Pop 唱片封面插画（80 年代日本）：画“地方”不画人群——泳池、现代主义别墅、棕榈和海边的车，天空占大面积深群青；硬边平涂、阴影是实心黑或深蓝块，标题放在天空或白边里；不要点名在世画家** — [Stylogeny / PromptBase / Leonardo.Ai](https://stylogeny.com/styles/city-pop-illustration/) · 实测 · 许可标注:未标注 · 次要子分类:1.3、5.7
- **#734 泼墨山水（pomo / 泼墨泼彩）：大块湿浓墨积成山体、云海用未着墨的宣纸表现、只用一两处细笔（松、亭、瀑布）做尺度锚点；元素越少越好，否则变成抽象墨团或普通水彩** — [Drawcue / Kiln & Ink / Sotheby's](https://drawcue.com/chinese-ink-painting-ai-prompts/) · 教程/文章 · 许可标注:未标注
- **#741 涂鸦街头艺术（graffiti）：先把整张图“喷在一面风化的混凝土或砖墙上”、让墙面纹理透过漆层，再写互锁箭头字（wildstyle）、黑描边加白高光、滴流和柔和的飞漆光晕；只写 graffiti 会得到白底上的干净涂鸦字体** — [Visual Sandbox / artpromptgenerator.org](https://visualsandbox.com/techniques/print/art-movements/graffiti-street-art/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.2
- **#744 特艺彩色三色带（Technicolor three-strip，1932–1950 年代中）：点名红宝石红、祖母绿、蓝宝石蓝三色并让它们“纯而分开、不混不渐变”，放在明亮的白底上、阴影是有颜色的深黑而不是灰；再配硬的正面棚灯和画布景，挡住“柔和褪色复古”的默认结果** — [Visual Sandbox / Flashboards / LzyPrompt](https://visualsandbox.com/techniques/colour/screen/technicolor-three-strip/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.7、8.3
- **#756 景泰蓝 / 掐丝珐琅（cloisonné）：先把画面设计成一格一格封闭的小区块，每格由细金丝围起、填一种釉色，烧成光滑如玻璃的表面；金丝本身就是轮廓线，配锐利的微距高光让金丝发亮** — [ArtStyles / AtomWords / Magic Eraser](https://artstyles.com/s/enamel-cloisonne-jewelry-design/mfjC5s11nzFMPnFJs7V6) · 教程/文章 · 许可标注:未标注
- **#762 蜡染（batik）：判断是不是蜡染的关键是蜡线——手绘的防染轮廓带一点抖动，蜡裂处渗入染料形成细而不规则的冰裂纹；冰裂只放在大色块里、疏密有变化，写成整齐网格就假了，颜色多了会像现代印花** — [ArtStyles / Art Styles Pro / PromptKoi / FaxianAI / PromptAtlas](https://artstyles.com/s/batik-art-style/9ZgYKQOYLk6BlnAXLNtS) · 教程/文章 · 许可标注:未标注
- **#771 中世纪挂毯要先分清两种：贝叶挂毯其实是“刺绣”——粗亚麻底上用羊毛线绣轮廓（茎绣）和铺线钉线填色，十种左右天然染色、横向叙事长卷加上下装饰边；真正的“织造挂毯”要写经纬纹理、阶梯状轮廓和有限的毛线色板** — [Wikipedia / PromptAtlas / SeaArt / PromptHero](https://en.wikipedia.org/wiki/Bayeux_Tapestry) · 教程/文章 · 许可标注:未标注
- **#777 敦煌莫高窟壁画风：先决定走“壁画感”（保留墙面、颜料层、裂纹、剥落，人物边缘可被墙吃掉）还是“高清复原感”（颜色回到饱和、背景压成一色），两套词别混写；年代词放句首定造型，飘带方向只写一个** — [AI Hub (melon-hub) / guunn / NavXD / Getty Conservation Institute](https://melon-hub.com/styles/dunhuang) · 教程/文章 · 许可标注:未标注
- **#783 土耳其水拓画 Ebru（paper marbling）：要同时写“最初的滴色方式”（石纹点滴、同心环）和“之后的工具动作”（直梳、交替耙、轻旋），留出细细的纸白脉线分隔颜色，否则多种饱和色会混成一摊泥；要单张独一无二，别要镜像重复** — [PromptAtlas / ggprompts / Art Styles Pro / Legnext](https://promptatlas.co/prompts/paper-marbling-prompt) · 教程/文章 · 许可标注:未标注
- **#795 刺子绣与襤褸 Sashiko / Boro：先分清两件事——刺子绣是白线平针绣出的几何纹（麻叶 asanoha、青海波 seigaiha，连续线条的“模样刺”或网格单针的“一目刺”），襤褸是一层层补丁拼叠的旧靛蓝布、刺子绣常用来把补丁缝牢；写出针孔、凸起的线、深浅不一的天然靛蓝和侧逆掠射光，质感才像真的缝出来** — [Kogei Japonica / C&T Publishing / Embroiderers' Guild of America / Japan Craft Finds / Voor AI / Deep Dream Generator](https://en.kogei-japonica.com/media/introduction/sashiko-boro/) · 教程/文章 · 许可标注:未标注
- **#818 霍赫洛马彩绘 Khokhloma：亮黑漆底+火红+金三色，母题要具体写“红草莓/花楸果、金色叶片和卷草、偶尔一只金鸟”，并写明是木碗、木勺、木盘上的厚亮漆面，否则模型只会出泛泛的“红金花纹”** — [Midlibrary / Civitai / Easy-Peasy.AI](https://midlibrary.io/library/khokhloma) · 教程/文章 · 许可标注:未标注
- **#820 乐烧 Raku 陶器：三个辨识点要同时写——釉面不规则的细密开片且裂纹被烟熏成炭黑、未上釉或缺氧处的哑光烟黑、局部铜/青铜色金属虹彩闪光；裂纹要集中在器物凸面受力处，背景保持中性，否则只会得到普通的冰裂纹瓷** — [ArtStyles / Magic Eraser / AtomWords](https://artstyles.com/make/concept-art/japanese-raku-ceramic-art-style) · 教程/文章 · 许可标注:未标注
- **#826 鱼拓 Gyotaku：要的是“真鱼涂墨压印”的偶然性——墨在鳞片和鳍条上时有时无、局部粘连缺墨或轻微溢出，纸白与墨自然交织；再配大片留白、一行小的毛笔字鱼名和一方红印，别写成精细的水墨工笔鱼** — [AhaPrompt / RazrAi / MagicEraser / Tripitaca](https://ahaprompt.app/prompt/japanese-gyotaku-fish-rubbing-variants) · 教程/文章 · 许可标注:未标注
- **#846 背景表现标签（非场所）：单色 ○ background、gradient / halftone / greyscale with colored background；花纹 argyle / checkered / honeycomb / polka dot / sunburst background；母题 floral / bubble / sparkle / paw print background；媒介 watercolor / paper / sketch background；边框 outside border、fading border** — [開発室RIN (rin87.com)](https://rin87.com/sd-background-prompt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3、1.5
- **#953 2D 动画视频提示：画风块单独成段、放最前、每个镜头原样复用（Japanese 2D anime, clean linework, flat colors / hand-drawn cel animation, flat cel shading, crisp shadow edges / 2D watercolor animation, painted backgrounds / charcoal sketch animation, visible paper texture）；夸张表情按时间顺序写“正常 → 突然变形（瞳孔缩成点、下巴掉下、五官简化成线）→ 停住”** — [Arcloop Handbook](https://arcloop.ai/handbook/en-US/how-to-write-2d-anime-animation-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.1
- **#1243 动漫模型提示词用“混合写法”：一句散文交代谁在哪做什么（姿势与构图），后面接逗号分隔的风格标签尾巴；风格词放最后、明确点名具体画风而不是只写 anime；不要在动漫提示词里塞 85mm、f/1.8 等摄影词** — [eroq（eroq.ai）](https://eroq.ai/blog/anime-ai-image-prompts) · 实测 · 许可标注:未标注 · 次要子分类:15.3
- **#1254 动漫成人角色防“画小”：主体层先写原创角色＋职业＋年龄类别（adult baker / adult coffee shop owner）；出图偏幼时只追加 adult proportions, mature face shape, less childlike expression 小改而非重写；cel-shaded 画风要特别留意脸偏幼** — [Imagic AI Blog（imagic-ai.com）](https://imagic-ai.com/blog/ai-anime-generator) · 教程/文章 · 许可标注:未标注 · 次要子分类:19.1
- **#1467 同一个世界的背景每张都不一样，是因为没定的部分 AI 每次随机填：把提示词分成上下两半——上半“世界规则”（地点、按物件逐一写颜色、材质、这个世界独有的物或现象、画风）一字不改每次照贴；下半“这一张”（时间与光、视点、放哪些东西放哪、不要什么）每张改写** — [コトハたちのストーリーアトリエ（story-atelier.coffeebreakagain.com）](https://story-atelier.coffeebreakagain.com/articles/worldbuilding-for-image-generation/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3

### 8.2 上色与塗り(8)

- **#139 日系赛璐璐 vs 厚涂的写法** — [Eimu 动漫插画用例](https://eimu.dev/use-cases/anime) · 实测 · 许可标注:未标注
- **#218 NovelAI 文档：上色标签与年代标签** — [NovelAI Documentation Art Styles](https://docs.novelai.net/en/image/tutorial-artstyles/) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.4
- **#255 塗り方标签：アニメ塗り/ギャルゲ塗り/厚塗り风/ベタ塗り/水彩** — [りんかイラスト 塗り方のプロンプト](https://rinkaillust.com/prompt-library/guide/coloring-style-prompts/) · 教程/文章 · 许可标注:未标注
- **#507 水彩颜料与纸张控制：写颜料名与纸重、写“未上色的白纸高光”和轮廓处积色，避免平涂** — [PromptMake Watercolor Wash Prompt Controls](https://promptmake.net/blog/watercolor-wash-prompt-controls) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.3
- **#655 涂色页（coloring page）：先写“可打印的规则”再写场景——外轮廓最粗、每个上色区都要闭合、细节只放在约十分之一的焦点区，禁止灰阶、阴影、密集排线** — [FreeArtGen Blog](https://www.freeartgen.com/blog/coloring-book-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5
- **#796 蜡画 Encaustic：颜料溶在热蜂蜡里、一层层加热熔合在木板上——要写“半透明的蜡层、底层颜色透出来、刮痕与刻线、浅浮雕的蜡脊、低调的黄油般光泽”，负面排除油画厚涂、树脂浇注、玻璃般透明和塑料光；古罗马埃及的法尤姆木乃伊肖像就是这种技法** — [Director's Lookbook / ArtStyles / Art Styles Pro / PromptAtlas](https://directorslookbook.app/look/encaustic-wax-painting/) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.3
- **#812 伊兹尼克瓷砖 Iznik tile：白底+钴蓝+绿松石+“凸起的番茄红”四件套缺一不可，所有花纹先用锰黑细线勾边再平涂上色；母题要写郁金香、康乃馨、风信子、石榴和弯曲带锯齿的萨兹叶（saz leaf），并说明是方砖拼成的墙板（看得见浅灰缝）和对称版式，否则只会得到泛泛的“蓝色土耳其花纹”** — [videocue / prompts.chat / ArtStyles / Midlibrary / Dergipark](https://videocue.io/looks/folk-turkish-iznik-ceramic) · 实测 · 许可标注:未标注
- **#830 荷兰代尔夫特蓝瓷 Delftware / Delft blue：它是锡釉陶（tin-glazed earthenware），不是景德镇青花瓷——乳白不透明锡釉盖住偏黄陶胎，钴蓝手绘花卉、风景、风车或中国风母题；要写 opaque tin-glaze、釉面可微剥露出黄胎、kwaart 铅釉高光，别写成透明釉下彩或葡萄牙 azulejo 砖墙** — [Dutch Delftware (delftsaardewerk.nl) / Midlibrary / Florida Museum](https://delftsaardewerk.nl/en/discover/what-is-delftware) · 教程/文章 · 许可标注:未标注

### 8.3 胶片与摄影风格(29)

- **#16 Portra 400 胶片风格写法** — [VisualSandbox](https://visualsandbox.com/techniques/photography/colour-film/portra-400/) · 教程/文章 · 许可标注:未标注
- **#154 胶片型号公式：shot on [film stock] + 一两个特征** — [God of Skills（AI 胶片模拟）](https://godofskills.com/guides/ai-film-stock-emulation) · 教程/文章 · 许可标注:未标注
- **#155 CineStill 800T 夜景写法** — [LocalBanana（Cinematic Film Looks）](https://www.localbanana.io/blog/cinematic-film-looks-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.4
- **#156 胶片风：先写属性，型号放最后当提示** — [ScreenWeaver Blog（Film Stock and Grade Prompts）](https://www.screenweaver.ai/blog/film-stock-grade-prompts) · 实测 · 许可标注:未标注
- **#157 Kodak Gold 200 / Ektar 100 / Portra 400 特征词** — [Floniks（Film Look and Color Grading）](https://floniks.com/learn/cinematography/film-look-and-color-grading) · 教程/文章 · 许可标注:未标注
- **#441 美食图要写成摄影 brief：菜与状态 → 光 → 机位 → 镜头 → 造型 → 调色** — [FoodPhoto.ai How to Brief an AI Food Photographer](https://foodphoto.ai/blog/brief-ai-food-photographer-prompt-patterns-beat-studio/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3
- **#453 蒸汽朋克最常见的失败：齿轮当装饰乱撒、管道悬空、用棕褐滤镜冒充** — [YouArt スチームパンク風ジェネレーター](https://youart.ai/ja/generator/steampunk-style) · 教程/文章 · 许可标注:未标注
- **#533 1940 年代黑色电影质感三件套：硬投影主光 + 体积烟雾 + 点名黑白胶片（如 Kodak Super-XX）** — [BudgetPixel Blog: Noir Shadows](https://budgetpixel.com/blog/noir-shadows-prompting-1940s-film-noir-chiaroscuro) · 教程/文章 · 许可标注:未标注
- **#535 恐怖氛围四层：主体“哪里不对” → 遮挡与环境 → 单一光源方向 → 媒介与年代（老照片、过期胶片、监控截图）** — [PromptZone: How to Prompt Dark, Atmospheric Horror Scenes in SDXL](https://www.promptzone.com/farrah_saleh/how-to-prompt-dark-atmospheric-horror-scenes-in-sdxl-8j4) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.3、5.1
- **#543 Aerochrome 彩色红外胶片：只让“活的植物”变洋红/红，天空深青蓝、皮肤苍白蜡质；不是整张图套粉色滤镜** — [Director's Lookbook: Aerochrome Infrared](https://directorslookbook.app/look/aerochrome-infrared/) · 教程/文章 · 许可标注:未标注
- **#562 故障艺术（glitch）：先定“必须保留的锚点”再放损坏，一次只换一种故障类型** — [FreeArtGen Blog: Glitch Art Prompts](https://www.freeartgen.com/blog/glitch-art-prompts) · 实测 · 许可标注:未标注
- **#570 拍立得（instant film）四层：直闪、胶片（灰黑、偏色、颗粒、轻微失焦）、相纸（底边更宽的白框）、瑕疵；描述相机而不是边框** — [Picsart Blog: AI Polaroid prompts](https://picsart.com/blog/ai-polaroid-prompts/) · 实测 · 许可标注:未标注
- **#571 拍立得细节三项：颗粒要“暗部多亮部少”、闪光衰减让中心比四周亮、底边明显更宽；漏光写清颜色与起始角** — [DigitBin: AI Polaroid Photo Maker](https://www.digitbin.com/ai-polaroid-vintage-film-photo-maker/) · 实测 · 许可标注:未标注
- **#583 麻胶版与木刻的区分：麻胶刀痕圆润自由、无木纹；木刻要写木纹与崩裂边；凸版没有“40% 的墨”，所有色调都得是平面块** — [Director's Lookbook: Linocut Print](https://directorslookbook.app/look/linocut-print/) · 教程/文章 · 许可标注:未标注
- **#588 Kodachrome 64 反转片：深蓝天、浓郁红黄、致密黑、极细颗粒；它是鲜艳厚重的，不是褪色或棕褐滤镜** — [Director's Lookbook: Kodachrome 64](https://directorslookbook.app/look/kodachrome-64/) · 教程/文章 · 许可标注:未标注
- **#608 胶片调色写在提示末尾的固定顺序：驱动该调色的光源 → 色彩落在哪里 → 黑位与反差 → 饱和度 → 质感，最后才写调色名** — [ScreenWeaver](https://www.screenweaver.ai/blog/film-stock-grade-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、15.1
- **#609 炭笔素描：要写炭笔种类（柳炭条/压缩炭）、纸的颗粒、先定明暗大块与边缘层级，高光写“未触碰的纸”或可塑橡皮擦提亮** — [PromptAtlas](https://promptatlas.co/prompts/charcoal-drawing-prompt) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.7
- **#610 炭笔晕擦不要失控：眼睛、手等焦点保留排线与清晰轮廓，晕擦只放在次要区域；风格强度太高时颗粒会吞掉结构** — [CapCut / Picasso IA](https://www.capcut.com/ideas/ai-image/ai-image-for-charcoal-drawing-style) · 实测 · 许可标注:未标注 · 次要子分类:7.4
- **#627 Holga 玩具相机：写“塑料中画幅 120 胶卷、6×6 方画幅”，再把缺陷一条条列出——近黑的暗角、中心稍清晰边角糊、单侧红色漏光、过曝高光；缺陷要不对称才不像滤镜** — [Visual Sandbox](https://visualsandbox.com/techniques/photography/camera-and-format/holga/) · 教程/文章 · 许可标注:未标注
- **#670 红青立体（anaglyph）要和故障艺术、色差边分开：是“整张第二幅图”往一侧平移，而不是像素块或径向色边；只留红与青两色、配暗底高反差** — [Director's Lookbook / Wikipedia / AtomWords](https://directorslookbook.app/look/anaglyph-double-vision/) · 教程/文章 · 许可标注:未标注
- **#694 漂白跳过（bleach bypass）：要同时写“去饱和”和“高反差、压黑、金属感高光”两半，只写 desaturated 只会得到灰而软的普通褪色** — [Visual Sandbox](https://visualsandbox.com/techniques/cinema/colour-grading/bleach-bypass/) · 教程/文章 · 许可标注:未标注
- **#695 胶片调色拆成四个可写的属性：中性点偏向、黑位与反差、饱和度留在哪里、质感（颗粒/光晕/暗角）；每种“看起来像某胶片”的需求都先翻译成这四项** — [Screenweaver](https://www.screenweaver.ai/blog/film-stock-grade-prompts) · 教程/文章 · 许可标注:未标注
- **#729 黑白胶片二选一：Ilford HP5 Plus 是“平反差、圆而软的中等颗粒、暗部有细节”，Kodak Tri-X 400 是“硬反差、粗而锐的颗粒铺满全画面、深黑”；模型默认把黑白胶片当高反差，还会只在暗部加噪点** — [Visual Sandbox（HP5 Plus / Tri-X 400）/ ImageGrain](https://visualsandbox.com/techniques/photography/black-and-white-film/hp5-plus/) · 教程/文章 · 许可标注:未标注
- **#730 Fujifilm Velvia 50 反转片：写“绿和红最饱和、阴影偏冷蓝、高光直接截断成白、几乎无颗粒”；它是风景片，人物皮肤会变得红而晒伤，只说“高饱和”会得到暗部打开、高光柔和的普通调色** — [Visual Sandbox Velvia 50](https://visualsandbox.com/techniques/photography/slide-and-instant/velvia-50/) · 教程/文章 · 许可标注:未标注
- **#747 美柔汀铜版（mezzotint）：整块版先摇满毛刺、印出来是天鹅绒般的黑，画面是从黑里“刮出、压亮”出来的——只有色调没有线条，深黑、柔灰、少量小而锐的高光；要和雕刻、蚀刻的排线明确区分** — [Director's Lookbook / ArtStyles / ArtTechniques](https://directorslookbook.app/look/mezzotint/) · 教程/文章 · 许可标注:未标注
- **#788 葡萄牙瓷砖画 Azulejo：先定格式——是“跨多块方砖的连续叙事壁画”还是“可重复的几何单砖纹样”，别让模型两样都做；钴蓝在锡釉白底上从冰蓝淡染到近黑深蓝，最亮处直接留白釉，配巴洛克卷叶边框和整齐一致的灰缝网格** — [Art of AI / Midlibrary / ArtStyles / Magic Eraser / Stable Diffusion Online](https://art-of-ai.com/art-style-full-list/lisbon-tile-illustration/) · 教程/文章 · 许可标注:未标注
- **#936 写实 LoRA 叠加三套配方（aiofm，Danrisi 同作者系列可互叠）：A 干净杂志 UltraReal 0.7 + UltraRealistic Project 0.5 + Realistic Amplifier 0.4；B 胶片感 UltraReal 0.6 + GrainScape 0.5 + UltraRealistic 0.4；C 2000 年代业余相机 2000s Analog Core 0.6 + UltraReal 0.4 + GrainScape 0.3（降锐度）；叠 3–4 个为上限** — [aiofm.info](https://aiofm.info/en/guides/realism-lora-stacking-guide) · 实测 · 许可标注:未标注 · 次要子分类:8.1
- **#970 写实感 = 敢写缺点的四股拉力：皮肤（visible skin pores, fine vellus hair on the cheeks, slight oily sheen on T-zone，“slight”不能丢）+ 光学瑕疵（natural light contrast, slightly underexposed, soft highlight rolloff）+ 构图随意（candid snapshot framing, slightly off-center composition, arm partially out of frame）+ 胶片颗粒收尾（fine film grain）；颗粒词别和锐利词同场** — [FlowPix AI 提示词工程](https://www.flowpixai.com/prompt-engineering/zhenrenzhouyu-f2a6c8.html) · 教程/文章 · 许可标注:未标注
- **#1459 “一眼 AI 感”按十个症状逐条对症加词，而不是笼统写 realistic：塑料皮→可见毛孔与细绒毛；HDR 均匀发光→单一方向光与硬阴影；过饱和→低饱和自然调色；死板居中→三分法偏心；过于干净→生活痕迹；千人一面→轻微不对称；无颗粒→细微胶片颗粒；假人站姿→重心偏移；乱打光→阴影方向一致；处处锐利→浅景深** — [Luxe Prompting（luxeprompting.com）](https://luxeprompting.com/p/your-ai-images-look-like-ai-here-s-the-fix) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3

### 8.4 配色与色调(15)

- **#168 色彩控制：theme / analogous colors / color contrast** — [スタジオ真榊 画像生成プロンプト大辞典（illustrious向け）（色彩）](https://studiomasakaki.com/articles/10051055/) · 教程/文章 · 许可标注:未标注
- **#216 色彩情绪标签与主题色统一** — [りんかイラスト Color & Mood Tags](https://rinkaillust.com/prompt-library/guide/color-mood/?lang=en) · 教程/文章 · 许可标注:未标注
- **#217 少色/双色表现：limited palette 与 greyscale with colored background** — [iPentec 数色のみで描画するプロンプト](https://www.ipentec.com/document/ai-image/image-generation-prompt-limited-palette) · 教程/文章 · 许可标注:未标注
- **#219 配色和谐：先选关系，再分主色/辅色/点缀** — [Morphic AI Illustration Color Schemes](https://morphic.com/resources/how-to/ai-illustration-color-schemes) · 实测 · 许可标注:未标注
- **#220 单色与互补配色的明暗三段写法** — [ZSky AI Color Palette Prompts](https://zsky.ai/blog/ai-color-palette-prompts) · 教程/文章 · 许可标注:未标注
- **#477 像素画 LoRA 的权重决定点的大小：调低权重点变小，负面加 monochrome 防发灰** — [romptn Magazine Stable Diffusionでドット絵を生成する方法](https://romptn.com/article/14233) · 教程/文章 · 许可标注:未标注 · 次要子分类:18.2
- **#622 装饰艺术（Art Deco）海报：严格中轴对称 + 只用 3–4 色（金、哑光黑、奶油白 + 一个宝石色点缀）+ 人字纹/锯齿/阶梯金字塔/放射太阳纹边框；单写 Art Deco 常跑成新艺术** — [pokanop AI Prompts & Skills / The Cascade Hub](https://pokanop.github.io/ai/prompts/images/styles/design-graphic/art-deco-illustration/) · 教程/文章 · 许可标注:未标注
- **#630 韦斯·安德森式配色与人物：粉彩不是全图降饱和——选 2–3 色并“指定贴在哪个表面”（墙粉、家具薄荷绿、线脚奶油、一个樱桃红小道具）；人物克制、直视镜头、姿态端正，用道具讲故事** — [Naviya Blog](https://www.naviya.chat/en/blog/wes-anderson-style-ai-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.3
- **#656 美式传统纹身 flash：粗而连续的黑线、限色（红绿黄蓝 + 黑）、点名经典母题（玫瑰、船锚、燕子、鹰、黑豹、蛇、匕首），横幅留空不让 AI 写字；别和细线、水彩、写实混写** — [Pixel Morpher](https://www.pixelmorpher.com/blog/ai-traditional-tattoo-design-guide) · 教程/文章 · 许可标注:未标注
- **#731 漫画网点纸（screentone）：所有灰都由清晰可见的规则网点组成，2–3 种密度分给不同表面，网点之间是“刀切”的硬边，局部用刀刮出白；写 black and white ink art，不要写 monochrome 或任何颜色词** — [Visual Sandbox / Kalon / The Cascade Hub / PromptCatalog](https://visualsandbox.com/techniques/styles/anime-and-manga/screentone/) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.1
- **#757 意大利未来主义（Futurism, 1909–1916）：动感不是摄影的运动模糊，而是“画出来”的——主体重复成 6–20 个重叠的分解相位、放射状力线把画面切成碎面、机器时代配色、选一个带速度的题材（自行车、电车、赛车、人群）** — [Director's Lookbook / Morphic / ArtStyles](https://directorslookbook.app/look/futurism/) · 教程/文章 · 许可标注:未标注
- **#814 墨西哥剪纸旗 Papel picado：要写成“一整张薄纸刻出来的镂空”——图案靠细“桥”连成一片、左右对称、边缘是锯齿或扇形；要做能切的图就写 connected pieces / single-sheet cutout 并避开过细的细节；挂在街上要写成串的彩色纸旗和风中摆动，配色固定为粉、橙、紫、绿松石** — [Chic Magazine / PromptBase / PromptUp / Kenerate AI](https://www.chicmagazine.com.mx/consejos/como-hacer-papel-picado-personalizado-con-inteligencia-artificial) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.2
- **#821 伊卡特 Ikat 扎经染织：先染纱后织布，所以花纹边缘一定是沿经线方向的羽毛状模糊和错位渗色，绝不能写 crisp edges；配合菱形、钻石、火焰形几何母题、手织棉的纱线质感和 seamless tileable repeat，才不会被当成普通的模糊花布** — [Texloom / Magic Eraser / Pattern Weaver](https://texloom.studio/blog/digital-batik-ikat-shibori-ai) · 教程/文章 · 许可标注:未标注
- **#824 乌克兰彩蛋 Pysanka（蜡染彩蛋）：它是“用蜂蜡写出来、按由浅到深的染缸一层层保留”的，不是画上去的——写 kistka wax-resist、蜡保留的清晰浅色线、最后一缸的深色（黑、深紫、靛蓝）做底，再点名八角太阳星、无尽回纹 bezkonechnyk 和地域母题，否则只会出泛泛的“彩绘复活节蛋”** — [Videocue / Design by Curio / pysanky.info / Moyens](https://videocue.io/looks/folk-ukrainian-pysanky-egg-pattern) · 教程/文章 · 许可标注:未标注
- **#833 非洲蜡印布 Ankara / African wax print：它是工业化蜡防印花棉布，不是手绘爪哇蜡染——高饱和 5–10 色、中大尺寸重复母题（几何、伞、扇、鸟、鞋等）、黑白结构线、双面颜色接近等深，再加一点蜡裂 crackle；别写成 batik 手工冰裂纹或静音配色** — [Pattern Weaver / MOMAA / Wikipedia](https://patternweaver.ai/blog/ankara-wax-print-pattern-design/) · 实测 · 许可标注:未标注 · 次要子分类:4.2

### 8.9 其他/待细分(5)

- **#563 Datamosh（压缩拖影）与普通故障条的区别：是“块状像素的流动与融化”，不是干净的错位条** — [Director's Lookbook: Datamosh](https://directorslookbook.app/look/datamosh/) · 教程/文章 · 许可标注:未标注
- **#601 锡版摄影（tintype）：黑漆铁板上的直接正像——整体偏暗偏平、高光带银色光泽、没有真正的白；左右镜像，边缘剪切带毛刺** — [Visual Sandbox](https://visualsandbox.com/techniques/photography/historical-processes/tintype/) · 教程/文章 · 许可标注:未标注
- **#680 钩针玩偶（amigurumi）：最关键的一句是“每一针都清楚可见”，再写螺旋圈、略不均匀的手工松紧和拼接缝；别写 plush / soft toy，那会变成光滑的毛绒玩具** — [Pokanop AI Prompts & Skills](https://pokanop.github.io/ai/prompts/images/styles/craft-materials/yarn-amigurumi/) · 教程/文章 · 许可标注:未标注
- **#807 缂丝 Kesi（通经断纬）：它是“织”出来的画，不是刺绣也不是印花——写清“生丝经线贯通、彩色纬线只在各自色块里来回、色块交界处留下细细的竖向缝隙（缂丝的“刀刻”感）”，再用戗色/结色写出同色系的阶梯式晕色；正反两面图案几乎一样，没有刺绣的浮线和线结** — [Chinese Textile Archive / Pictorial Silks / U of Oregon Mellon Projects / U of Alberta Museums](https://chinastitches.com/en/research/reading-kesi-technique) · 教程/文章 · 许可标注:未标注
- **#827 瓦哈卡木雕彩绘神兽 Alebrije：写“想象的混种动物 + 柯巴木或纸浆雕刻 + 满身密集的点、条纹、扇贝纹，每块面一种花纹”，用哑光丙烯的饱和洋红、钴蓝、青柠、橙；明确不是卡通怪兽，也不是亡灵节骷髅** — [Directors Lookbook / Midlibrary / Magica](https://directorslookbook.app/look/oaxacan-alebrije-colour/) · 实测 · 许可标注:未标注

## 9 妆容专项(2 条)


### 9.1 整体妆容与状态词(1)

- **#433 妆容词要和“状态词”分开：blush≠red cheeks、red lipstick≠red lips** — [UruruAILab メイク・化粧プロンプト一覧](https://ururuailab.com/sd-prompt-makeup/) · 实测 · 许可标注:未标注

### 9.2 眼妆唇妆与特殊妆(1)

- **#435 左右不同与特殊妆：mismatched eyeshadow、two-tone eyeshadow、hikimayu、aegyo sal** — [aiaicreate Stable Diffusionのメイクプロンプト一覧](https://aiaicreate.com/sd-prompt-makeup/) · 教程/文章 · 许可标注:未标注 · 次要子分类:17.2

## 10 发型饰品(92 条)


### 10.1 发型发色与刘海(63)

- **#19 发型标签分组（Danbooru 发型分类）** — [Latent Tags (Danbooru)](https://tags.latent.moe/en/g/hair_styles) · 教程/文章 · 许可标注:未标注
- **#51 NovelAI 文档：发长/发型/刘海/呆毛分类** — [NovelAI Docs (官方文档，版权保留，仅摘要+短标签)](https://docs.novelai.net/en/image/tutorial-charactercreation/) · 官方文档 · 许可标注:官方文档版权保留(仅摘要)
- **#70 n714 发色发型词库** — [GitHub n714/stable-diffusion-prompt-library-zh_CN (MIT)](https://github.com/n714/stable-diffusion-prompt-library-zh_CN) · 仓库 · 许可标注:MIT
- **#145 发型分解指定：长度→质感→发型→刘海→颜色** — [blogcake 髪型の英語名【画像生成AI用】](https://blogcake.net/hair-style/) · 教程/文章 · 许可标注:未标注
- **#146 Illustrious 发型标签实测 24 个** — [SirenRender Prompt Library（发型）](https://prompts.sirenrender.com/illustrious/hairstyle-prompts/) · 实测 · 许可标注:未标注
- **#147 ponytail/twintails 不要拆写 + 发质标签** — [note みし [SDXL] Pony系,Illustrious系髪タグまとめ](https://note.com/mith_mmk/n/n4c5f0dd4ce49) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.4
- **#148 刘海细分标签速查** — [note みし [SDXL] Pony系,Illustrious系髪タグまとめ（前髪）](https://note.com/mith_mmk/n/n4c5f0dd4ce49) · 教程/文章 · 许可标注:未标注
- **#149 NovelAI 发型大全：长度分级与侧发** — [で、AIはなんて？ 髪型のプロンプト大全【NovelAI】](https://ai-nante.com/novelai-hairstyle-prompt-list/) · 教程/文章 · 许可标注:未标注
- **#150 偏男性向发型与短发细分** — [note やまこー NovelAIプロンプト ヘアースタイル編](https://note.com/koseki_yamaki/n/n363ab35d4833) · 实测 · 许可标注:未标注
- **#327 BREAK 的正确切分：按“不想混在一起的组”切，不要切同一个人** — [なないろ note Forge Couple 使い方とプロンプト基本構文](https://note.com/nonb0716/n/n02ce7117ac22?hl=en) · 实测 · 许可标注:未标注
- **#346 风吹头发基础：floating hair + wind 一起写才确实** — [りんかイラスト 髪がなびくプロンプト](https://rinkaillust.com/prompt-library/guide/wind-hair-prompts/) · 教程/文章 · 许可标注:未标注
- **#378 髪飾り：先定发型再只加一个饰品，颜色写成“色+饰品名”一个词** — [Rinka Illust 髪飾りのプロンプト一覧](https://rinkaillust.com/prompt-library/guide/hair-accessory-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.2
- **#380 发饰会改发型：hair ribbon / scrunchie / hair bobbles 会把头发变成扎起来** — [freecraftlog 髪型プロンプト一覧115種（Illustrious 実測）](https://freecraftlog.com/comfyui-hairstyle-prompt-guide/) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.2
- **#382 头上蝴蝶结的位置：top / side / front / back of head** — [Civitai Hair Bow Variation LoRA](https://civitai.com/models/197356/clothing-hair-bow-variation) · 教程/文章 · 许可标注:未标注
- **#843 刘海 bangs 18 种对比：blunt bangs（齐刘海，更密更短）vs straight bangs（较稀较长）、swept / diagonal / parted / crossed / arched / braided bangs、curtained hair、hair between eyes、hair over one eye、bangs pinned back、forehead；不想让眼睛透过头发显示就在负面加 eyes visible through hair** — [イラ裏レシピ (iraura.net)](https://iraura.net/chara/bangs-guide/) · 实测 · 许可标注:未标注
- **#874 发质 6 种：straight hair、wavy hair、curly hair、fluffy hair、messy hair、flipped hair（外翘）；messy hair 会被 blunt bangs 抵消；只想在脸两侧各翘一处用 hair flaps；curly 可能把鬓角卷成筒，负面 drill sidelocks 能抑制但会改变整体发型** — [イラ裏レシピ (iraura.net)](https://iraura.net/chara/hair-texture-guide/) · 教程/文章 · 许可标注:未标注
- **#875 侧发 sidelocks 7 种：sidelocks、single sidelock、asymmetrical sidelocks、low-tied sidelocks（后接 hair scrunchie / hair bobbles 指定发饰）、drill sidelocks（配 straight hair 防止后发也卷成钻头）、hair flaps、hime cut（单用=齐刘海+长直发+水平侧发）** — [イラ裏レシピ (iraura.net)](https://iraura.net/chara/sidelocks-guide/) · 教程/文章 · 许可标注:未标注
- **#895 马尾 13 种：ponytail、high ponytail、low ponytail、side ponytail、low side ponytail、short ponytail（short hair, ponytail = 短与中之间）；长度用 medium / long / very long hair 调；看清长度要 full body；负面 high ponytail 可让马尾回到标准高度；搭配刘海 straight / swept / crossed / asymmetrical bangs** — [イラ裏レシピ (iraura.net)](https://iraura.net/chara/ponytail-guide/) · 教程/文章 · 许可标注:未标注
- **#896 编发 14 种：single braid、twin braids、side braid、front braid（垂在身前，不写长度会整头并成一股）、crown braid、half up braid、braided bangs、braided hair rings、multiple braids（相近 quad braids）；不写角度或用 from side 时辫子更容易垂在背后** — [イラ裏レシピ (iraura.net)](https://iraura.net/chara/braid-guide/) · 教程/文章 · 许可标注:未标注
- **#897 双马尾 17 种：twintails、low twintails、short twintails、folded twintails（环形）、medium / long / very long / absurdly long hair, twintails、twintails, big hair（增量）、curly / wavy / messy hair 组合，与 blunt / parted / swept / diagonal / arched bangs、hair over one eye 组合；长度在中与长之间用 middle hair** — [イラ裏レシピ (iraura.net)](https://iraura.net/chara/twintails-guide/) · 教程/文章 · 许可标注:未标注
- **#898 发长 6 级：very short hair → short hair → medium hair → long hair → very long hair → absurdly long hair；更短用 pixie cut，和 short 同长的造型有 bob cut，中长之间用 middle hair；超长发配 full body 看整体轮廓** — [イラ裏レシピ (iraura.net)](https://iraura.net/chara/hair-length-guide/) · 教程/文章 · 许可标注:未标注
- **#923 双马尾与半扎发细分：high-set twintails / low twintails / long / thin twintails / uneven twintails / quad tails / two side up；半扎 half updo, half up half down braid, one side up, claw clip, single hair bun, man bun** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/twintail-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#929 照片编辑“身份保持清单”（prompta 图库 photo-edit 系列合并）：Preserve identity, eye shape, nose, jawline, hair length/color, hairstyle, eyebrow shape, lip color, makeup state, clothing color/fit, accessories, background exactly as the source → Adjust only … → Output at the original resolution → Do not regenerate from scratch, only operate on the existing pixels** — [プロンプタ (prompta.jp)](https://www.prompta.jp/prompt/pose-correct-face-forward) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.1
- **#958 侧脸换人的原因与五步修复：正面参考只告诉模型眼距、嘴宽、发际线，不告诉鼻高与下巴深度——①先做 0°/45°/90° 角度参考表并人工筛选 ②按 0→30→60→90° 小步旋转，每步都与最初正面对比 ③用部位词写出要守的形（额头倾斜、鼻梁、鼻尖突出、唇形、下巴突出、下颌线）④每次都喂已批准的图，不退回纯文字 ⑤只改相机角度，光、年龄、发型、服装、画风全部固定** — [りんかイラスト AIニュース (rinkaillust.com)](https://rinkaillust.com/prompt-library/news/ai-news-character-side-profile-face-fix/) · 实测 · 许可标注:未标注 · 次要子分类:2.2、8.1
- **#966 卷发要写到颗粒度才不换发型：卷径（羊毛卷 2–3cm 密卷 / 蛋卷头 4–5cm 规则压纹 / 大波浪 8–10cm+ 只在发尾两三段弯 / 泰迪卷细碎小卷）+ 卷向（内扣包脸 / 外翻）+ 发量（蓬松发根立体 / 适中服帖）+ 分区（刘海类型、高层次 vs 内层次）；只写“卷发”两字最随机** — [FlowPix AI 提示词工程](https://www.flowpixai.com/prompt-engineering/juanfaml-6c3e28.html) · 实测 · 许可标注:未标注
- **#984 冷门特殊发型标签：cinnamiku hairstyle（上双马尾+双丸子+发圈+大发带）、bow-shaped hair（头顶蝴蝶结形发）、cone / donut hair bun、hair rings、crown braid、hime cut、multi-tied hair（泡泡辫，加 ponytail 更稳）、hair flaps（侧面翘起的发束，+blunt ends=睡乱感）、wolf cut + very long hair（女性化狼尾）、drill hair / twin drills / drill sidelocks / multiple drills、huge / heart ahoge、hair intakes、cable hair、kishimen hair（扁宽带状发片，GPT Image 用 thick flat hair locks, wide flat ribbon-like hair panels 描述）** — [で、AIはなんて？ (ai-nante.com)](https://ai-nante.com/special-hairstyle-prompts/) · 教程/文章 · 许可标注:未标注
- **#1000 多轮交接式工作流（Runway Agent 示例合并）：时装大片按五轮生成、每轮输出交给下一轮——选角（5 人白墙正面头像，“自然肤质、别太完美太对称”，一次出 6 组阵容挑选）→ 发型 → 妆容与角色设定表 → 服装系列 → 拍摄；剧情短片先锁死再生成：空场景底板（10 张无人无车的宽阔外景，选中那张决定最终的光、镜头质感和调色）→ 每个角色三格设定表（正面、背面、特写）→ 走位 → 机位覆盖 → 最后一条提示把所有参考绑成一个 15 秒场景** — [Runway Prompts](https://runway.com/prompts/casting-to-campaign) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3
- **#1008 发型是六个决定、按序写：长度（到哪结束）→ 刘海（什么框住脸）→ 形（披、扎、编、盘）→ 质（直、波浪、卷、湿）→ 色（单色或双色图案）→ 收尾（光泽、光与动感）；发型词紧跟主体、在服装前（1girl, solo, silver hair, long hair, blunt bangs, blue eyes），先写颜色再写形状，收尾词可和光一起放后面** — [PROMPT ABYSS](https://promptabyss.com/hair-prompt-master-guide/) · 教程/文章 · 许可标注:未标注
- **#1015 髪型カタログ160种：长度/款式/盘发/三股辫分组挑，各组只挑一个主结构；wolf cut 可能冒出狼耳、bowl cut 是锅盖头** — [つぶやきマガジン](https://tsubuya-ki.net/sd-hairstyle-prompt/) · 实测 · 许可标注:未标注
- **#1024 髪色进阶：渐变写“A to B”、ombre 写根暗梢亮、内层色写“hidden X underneath”、挑染写“X with Y highlights”，串色用 BREAK 隔开** — [プロンプタ](https://www.prompta.jp/guides/hairstyle-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#1029 双人描き分け的分阶段排错：先只用“发色+发型+服装+左右位置”四项测试，两人按同一顺序写属性，特征拉开差距，横幅+半身先稳，再逐级上 BREAK→区域提示→ControlNet** — [Development Through AI（Stable Diffusionで2人の描き分け完全ガイド）](https://developmentthroughai.com/stable-diffusion_two/) · 实测 · 许可标注:未标注
- **#1037 刘海与发色的细分标签：center-flap bangs（M字刘海）、hair intakes（中分翘角）、bangs pinned back、light-/dark-XXX hair 调发色明暗；colored inner hair 内外色难分开指定，多人时发色会串需要分区** — [DCAI AI Illustration Blog](https://www.digitalcreativeai.net/en/post/introduction-prompts-ai-illustration-hairstyle-ornaments) · 实测 · 许可标注:未标注
- **#1061 三つ編み/编发要同时写根数和位置：只写 braid 一根两根随机；一根 single braid、两根 twin braids，位置用 side braid / french braid / crown braid / braided bangs；编完再盘只选 braided bun 或 braided ponytail 之一** — [プロンプタ（prompta.jp）](https://www.prompta.jp/guides/braid-prompt-guide) · 实测 · 许可标注:未标注
- **#1073 髪型按“长度＋前髪＋质感”组合写；模型易错的髪型要单独处理：bowl cut 会画出碗（负面加 bowl）、cornrows 难出（加权并在负面写 straight hair）、女性 buzz cut 常变成波波或侧剃、多股辫 tri/quad braids 再现率低** — [AIインサイト研究所](https://ai-insight-lab.com/prompt-hairstyle/) · 教程/文章 · 许可标注:未标注
- **#1089 发型拆成部件写：颜色 → 长度 → 前发 → 侧发 → 扎的位置 → 发饰，标签版把发型标签紧跟角色标签放一起，自然语言版给头发单独一两句；姬发式易丢脸颊处侧发、丸子头易滑到侧边，标签版出错就改用自然语言写明位置** — [PixAI Blog](https://blog.pixai.art/en/anime-hairstyle-prompts-bangs-guide/) · 实测 · 许可标注:未标注
- **#1099 发型标签实测稳定度：长度词（short/long/medium hair）与扎法词（ponytail、braid、bob cut、pixie cut）三种子都稳；wolf cut 会画出真狼、bun 会把服装带成和风、bedhead/disheveled 会把衣服往背心吊带方向带，属于有副作用的发型词** — [KawaiiPromptLab](https://kawaiipromptlab.com/en/tips/hair-style-prompt-guide/) · 实测 · 许可标注:未标注
- **#1122 动漫发型设计三步：先定长度、分线、外轮廓，再加质地；挑染写清位置；补背面与侧面；饰品等发型定稿后只加一件并给出确切位置** — [Lewdora Guides](https://www.lewdora.com/guides/anime-ai-hairstyles) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.2
- **#1135 发型提示的七槽公式：保留项＋剪裁＋长度（以身体部位为尺）＋质感＋刘海与分缝＋发色＋完成度；波波头写到下巴/下颌/锁骨，层次写从哪里开始，精灵短发顶部与两侧分开写** — [Dropshot AI Blog](https://aistudio.dropshot.io/en/blog/hair-styles-with-ai) · 教程/文章 · 许可标注:未标注
- **#1159 头饰与装身具选词：hair_ribbon（发带）≠ bow_tie（领结）、hairclip 要看与刘海/侧发的位置、eyepatch（单眼）≠ blindfold（双眼）、anklet 比 ankle_chain 范围更广；先从脸周围选，再定佩戴部位，一次只加一件** — [METACAMP：ABYSS](https://meta-camp.net/accessories-prompt/) · 实测 · 许可标注:未标注 · 次要子分类:10.2
- **#1164 Illustrious 头顶发束标签对比：ahoge / huge ahoge / heart ahoge / dyed ahoge（可写 red dyed ahoge 指定尖端色）与 antenna hair / heart antenna hair / hair intakes（效果弱时加权 1.2）** — [イラ裏レシピ（iraura.net）](https://iraura.net/chara/ahoge-guide/) · 实测 · 许可标注:未标注
- **#1178 女性发型 100 词英文清单（PROMPTCACHE）：编发系、盘发系、马尾系、波浪系、短发剪法分组可直接抽词** — [PROMPTCACHE（promptcache.com）](https://promptcache.com/ai-artwork-prompts/fashion/hair_feminine) · 教程/文章 · 许可标注:未标注
- **#1193 头部饰品中英对照细分表：头带/发夹/头花/头饰按材质再细分（珍珠发夹、梳形发夹、羽毛头饰、水晶头饰），并附耳饰、眼镜框型、颈部饰品与易冲突发型词提醒** — [优源网（youyuanvip.com）](https://www.youyuanvip.com/1970.html) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.2
- **#1214 头部饰品 Danbooru 标签按部位分组：髪飾り（hair tubes / hair bell / hair bobbles / kanzashi / hair stick…）与頭・額（head chain / laurel crown / bindi / triangular headpiece…）；新模型更吃 Danbooru 标签，弱的标签调权重或减人数** — [aiaicreate（aiaicreate.com）](https://aiaicreate.com/sd-prompt-hair-accessory/) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.2
- **#1225 发型提示词按九格表写：任务（生成/编辑）→要保留的身份特征→剪裁几何（French bob、butterfly layers、wolf cut）→长度落点（下颌/锁骨/肩/背中）→发质（loose wave、3B curl、4C coil）→颜色与分布（espresso base + copper ribbons）→完成度（air-dried、glossy blowout、soft flyaways）→机位→不许改的东西** — [MiniMax H3 AI Video Blog（minimaxh3.tv）](https://minimaxh3.tv/blog/hairstyle-prompts-for-ai) · 教程/文章 · 许可标注:未标注
- **#1244 编发/盘发写“结构 + 质感 + 能看见它的角度 + 最多一个饰品”：single French braid、two Dutch braids、low chignon at the nape 这类可数结构比 elegant updo 稳定；背面或三分之四侧面才看得清编发；多个发夹+丝带+夹子会糊成一团** — [femimg（femimg.com）](https://femimg.com/blog/makeup-and-hair-led-beauty-editorial-with-ai) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#1257 发型按美发师思路拆成「前发／侧发／后发」三块写，并主动做“减法”防头顶两侧鼓包（ハチ張り）：写 light layers、ears visible、tucked behind ears 收住侧面体积；扎发写 high/low ponytail＋tied hair 固定结的位置；渐变色写 gradient hair fading into…towards the tips；负面写头发融进衣服/分叉毛束** — [LIBER shibuya BLOG（liber-shibuya.com）](https://liber-shibuya.com/blog/hair-prompt-stable-diffusion-guide/) · 教程/文章 · 许可标注:未标注
- **#1274 发型按“基础型→变体”两级写：先定发色＋基础发型（ponytail / twin tails / bob / hair bun / braid），再换成具体变体（high / low / side / braided ponytail，double / side / low / braided bun，double / side braid，drill hair、hime cut、wolf cut 等）；动感加 hair blowing in wind** — [Living with AI（living-with-ai.com）](https://living-with-ai.com/seaart-hairstyle-prompt/) · 教程/文章 · 许可标注:未标注
- **#1336 髪型别只写名字：按「长度・前髪・サイド・結び方（含高度）」四要素拆开写；标签型模型对“高め/内巻き”这类程度词反应弱，自然文模型能把位置和形状写进去；结扎位置、长度用身体基准点、要保留的发饰点名保护** — [Cochi AI Blog（cochi-404.hatenablog.com）](https://cochi-404.hatenablog.com/entry/2026/11/13/184020) · 实测 · 许可标注:未标注
- **#1368 发色要写“染发师的配方”而不是一个颜色名：色号要连名字一起写（只写数字模型可能不上色），浅色系要描述“日光下看起来像什么”并锁定色系（只写 very light ash blonde 四次里三次变银灰）；挑染/渐变用脸上的点（耳、下巴、肩）标出过渡起点** — [PNZ Medya（pnzmedya.com）](https://pnzmedya.com/en/blog/ai-hairstyle-hair-color-try-on-prompts) · 实测 · 许可标注:未标注
- **#1384 编发/脏辫/卷发这类纹理发型要“点名具体编法＋写进真实瑕疵”：只写 braids 会得到一根油亮的通用麻花辫；写 knotless box braids、straight-back cornrows、Fulani braids 等具体款式，再加分缝露头皮、发根新长、发际线碎发、太阳穴细短绒发、每股辫子的毛绒光晕、松紧略不均；加一道边缘光才看得见碎发** — [AI Creative OS（guides.aicreativeos.com）](https://guides.aicreativeos.com/guides/braids/) · 实测 · 许可标注:未标注
- **#1400 侧马尾/发圈这类“单侧发饰”要按人物自己的解剖左右写（her left ear、below the crown），不要写画面左右：画面左右在正面和背面会翻转；但实测即使写明“发圈在远侧、被头挡住”，右侧面像仍会把发圈和发束画到近侧——这是模型短板，远侧单侧发饰要么换能看见的角度，要么出图后局部修** — [lilting channel（lilting.ch）](https://lilting.ch/en/articles/moss-image-side-ponytail-captions) · 实测 · 许可标注:未标注 · 次要子分类:10.2
- **#1432 写实人像的发际线与碎发：“no frizz/完美发型”等于在要一顶假发，要正面写“几缕细碎发在头顶与太阳穴处受光”；发际线要有方向不一的短绒毛、分缝处露出头皮、发丝交叉而不是整片贴合；放大发际线时开头声明“这不是新照片而是同一张图的放大裁切”，否则发型会被重做** — [Fauxshoot（fauxshoot.com）](https://fauxshoot.com/guides/realistic-ai-people/) · 实测 · 许可标注:未标注
- **#1452 NovelAI 双人图不混脸：人数与构图放最前，再写“角色 A 块”“角色 B 块”（发色、瞳色、发型发长、服装、动作、左右位置各归各块），背景光照镜头画质放最后；先各自单人出图确认稳定再合成；负面词里不要写某个角色的专属特征（写 black hair 会伤到黑发角色）；交换两块的左右位置做对照验证分区是否生效** — [笙亿网络策划（zjcp.cc）](https://www.zjcp.cc/ask/18046.html) · 实测 · 许可标注:未标注
- **#1464 发型出图要先按“长度决定景别”：短发（寸头、pixie）用头肩特写，中长发用腰上景并写明“从头顶到发梢整头都在画面内、发梢不出框”；发型崩了先只生成发型，成功后再加脸和服装；发饰与手互动（别发夹、扶眼镜）单独先出“手＋饰品”特写** — [Postype 하리보오/유미유（postype.com）](https://www.postype.com/@hkposs-write/post/22568439) · 教程/文章 · 许可标注:未标注
- **#1480 发型提示词按“长度→发质→剪法→造型（马尾/双马尾/编发/丸子头/侧发）→发色与多色→刘海→呆毛→发饰”分模块拼，每块挑一两个词；想要画面有故事感就加“头发互动”动作词（整理头发、甩头发、编发），并留意手指** — [VisionPalette AI](https://visionpaletteai.com/news/ai-art-hair-prompt-guide) · 实测 · 许可标注:未标注
- **#1512 头巾（hijab）写成“颜色＋面料＋包法＋覆盖范围”四件：包法点名 classic wrap / modern turban / formal layered / one-pin / rectangular fold / sport，再交代末端搭在哪、用什么别针；只写 hijab 一个词时颜色会被场景主色带偏，发型词要整句删掉** — [EditThisPic](https://editthispic.com/edit/ai-hijab-styler) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.2、10.4
- **#1536 头发不糊成头盔要分四层写：剪裁结构（偏分背头/法式微卷/高马尾＋发冠）→发丝质感（一缕缕分开、自然光泽、额前细碎绒发）→环境力学（微风拂过、强风扫过脸、雨水打湿贴在额头、发梢滴水）→透光（逆光发丝金边、半透明发缘）** — [黄果短剧AI](https://huangguoai.run/prompts/library/character/hair-styles-and-colors-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、5.5
- **#1568 风吹头发要写“风从哪边来＋头发往哪边流”，并让头发、衣摆、草木同向动：正面迎风头发全贴到脑后看不出飘，改成斜侧来风让头发流向一侧；风弱只会显得乱，要写“被风大幅吹向一侧”；短发靠刘海和发梢的晃动加衣物小物补足** — [撮り方のなまえ図鑑（shot.ui-name-zukan.com）](https://shot.ui-name-zukan.com/shot/wind-hair/) · 教程/文章 · 许可标注:未标注
- **#1600 鲨鱼夹（claw clip）盘发四组实测：发色、长度、盘法（低位扭髻、半扎、高位丸子、双扭）和针织/羊毛面料都稳，最不稳的是夹子位置和夹子本身——“at the nape”会被挪到后脑，small/medium 会画成发卡；位置要换两种说法写两遍、夹子写 large＋弧形＋齿** — [ZView Space（zview.space）](https://zview.space/articles/claw-clip-hairstyle-prompts-four-updos-tested-in-moss-image-sft/en) · 实测 · 许可标注:未标注 · 次要子分类:4.2、8.1
- **#1616 发夹（hairclip）单标签用法：放在发型标签之后、服装之前，配“swept bangs”给发夹一个“别住刘海”的理由；模型常画成两枚或 X 形交叉一对，数量无法靠标签锁定，发色紧贴长度标签以减少夹子颜色渗到头发** — [Promtable（promtable.com）](https://promtable.com/danbooru-tags/hairclip) · 实测 · 许可标注:未标注
- **#1632 发型提示词按“剪裁与长度→纹理与光泽→颜色与分缝/刘海→视角与约束”四块写：用具体剪裁名（chin-length blunt bob、collarbone lob、butterfly layers）代替“好看的发型”，避免互相矛盾的质感词，换发型时写明“只改头发、其余不变”** — [Seedance Blog（seedance.tv）](https://www.seedance.tv/blog/hairstyle-prompts-for-ai) · 教程/文章 · 许可标注:未标注
- **#1636 双人画面防“长成兄妹脸”：左右两人各写一组显著差异（发长发色、眼镜有无、脸型圆/长/方、身高差），再单独加“两人不要互相相似”；写清两人距离（肩膀自然相碰/隔一拃），手优先选看不见手或手臂搭肩，牵手时写“各自五指、重叠处自然”并多抽几次** — [프롬프트보스 가이드（kmg.ai.kr）](https://kmg.ai.kr/promptboss/guide/couple-photo/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.6、16.2
- **#1648 发饰要写“具体位置＋材质形容词”而不是只写名字：silver hairpin on one side、pink ribbon tied to bun，再用 above the ear / at the nape of the neck 定位；渐变发色用“底色 with 某色 ombré/balayage”并补发根与挑染词** — [Hakky Handbook（book.st-hakky.com）](https://book.st-hakky.com/en/data-science/how-to-achieve-stable-hairstyle) · 教程/文章 · 许可标注:未标注

### 10.2 发饰与首饰(10)

- **#17 发饰/饰品标签基础（hair ornament 系列）** — [りんかワールド 饰品指南](https://rinkaillust.com/prompt-library/guide/accessory-tags/?lang=en) · 教程/文章 · 许可标注:未标注
- **#71 n714 发饰/首饰/装饰词库** — [GitHub n714/stable-diffusion-prompt-library-zh_CN (MIT)](https://github.com/n714/stable-diffusion-prompt-library-zh_CN) · 仓库 · 许可标注:MIT
- **#379 发饰故障表：不出、变多、颜色跑到衣服上、花浮在空中** — [Rinka Illust 髪飾りのプロンプト一覧（失敗と直し方）](https://rinkaillust.com/prompt-library/guide/hair-accessory-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.1
- **#1258 耳饰不被“吃掉”：写明金属＋款式＋形状（gold stud earrings with a small pearl / silver hoop earrings），加 sharp details on jewelry、realistic metal texture、earrings remain intact；头发别在耳后、头稍转让耳垂和耳饰连接点露出来——耳朵被头发盖住或贴平时耳饰最容易融进皮肤** — [Portraze Guides（portraze.com）](https://portraze.com/guides/how-to-stop-ai-from-eating-your-earrings-in-headshots) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.5
- **#1290 发夹/侧边发饰要选“看得见它的机位”：正面近景里耳上发夹几乎看不到，改用三分之四侧脸或侧面，并写明左右与位置（above the left ear）；项链类反之用正面近景** — [LaonGEN Blog（laongen.com）](https://laongen.com/blog/20260324-accessory-lookbook/) · 实测 · 许可标注:未标注
- **#1320 饰品不浮、不乱的公式：种类＋材质＋颜色＋大小＋个数＋装着位置＋想展示的构图，一次只加一件；同时要多件时按耳、颈、发分句写，耳饰要先“把耳朵露出来”** — [kawasyo web AI（kawasyo.online）](https://www.kawasyo.online/ai-beauty-accessory-prompts/) · 实测 · 许可标注:未标注 · 次要子分类:10.1、10.3
- **#1448 发饰要“装在它真正被戴的位置”并配对应发型：鲨鱼夹（claw clip）咬住拧转的盘发、发圈缠在高马尾根部、发箍压在头顶、蝴蝶结系在半扎发的后脑；同一件饰品在直发/卷发/粗发/细发上看起来大小不同，机位按饰品选（夹子用背面/侧面，发箍用正面）** — [AI Fashion Models（ai-fashion-models.com）](https://ai-fashion-models.com/tools/ai-hair-accessories-model) · 实测 · 许可标注:未标注 · 次要子分类:10.1
- **#1496 耳机当饰品写成“挂在哪、贴着谁、什么材质”：头戴式耳机要写清是戴在头上还是挂在脖子上，挂颈时要“顺着颈部与锁骨的弧度、轻贴衣领”，并写耳罩软垫与头梁哑光/金属材质、跟随原图光向的高光与投影** — [Gadrex](https://gadrex.com/add-realistic-headphones-to-image-with-ai/) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.2
- **#1552 发饰画错（蝴蝶结变花、颜色发暗、位置偏、边缘糊）别整图重抽：局部重绘只框发饰并带一点周围头发，提示词只写选区里的东西（发饰类型＋形状＋颜色＋“naturally attached, hair flowing around it”），去噪 0.65–0.75、蒙版模糊 4–8** — [极客日志（zeeklog.com）](https://zeeklog.com/bi-di-li-stable-diffusionjiao-cheng-jie-he-inpaintingxiu-fu-ju-bu-xi-jie-ru-fa-shi-6) · 实测 · 许可标注:未标注 · 次要子分类:10.1、16.2
- **#1553 佩戴首饰的人像图：提示词写“除首饰以外的一切”（模特、服装、领口、发型、光、情绪），首饰交给参考图；明写 no other jewellery 防止模型自己加配饰；按类别核对位置与长度（短链贴喉、长链过锁骨、耳坠按真实长度下垂）** — [Jewel AI Studio](https://www.jewelaistudio.com/blog/how-to-create-model-wearing-jewellery-photos-with-ai) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.1

### 10.3 眼镜(7)

- **#221 眼镜形状 24 种与镜片颜色** — [で、AIはなんて？ メガネのプロンプト集](https://ai-nante.com/glasses-prompts/) · 教程/文章 · 许可标注:未标注
- **#222 眼镜动作、佩戴位置与反光不透明** — [で、AIはなんて？ メガネのプロンプト集](https://ai-nante.com/glasses-prompts/) · 教程/文章 · 许可标注:未标注
- **#845 眼镜 eyewear 标签体系：框色 ○-framed eyewear、镜片色 ○-tinted eyewear、框形 round/rectangular/semi-rimless/under-rim eyewear、款式 aviator / coke-bottle / pince-nez / monocle，动作 adjusting eyewear、looking over eyewear、eyewear on head、holding removed eyewear** — [開発室RIN (rin87.com)](https://rin87.com/sd-eyewear-prompt/) · 教程/文章 · 许可标注:未标注
- **#968 眼镜模特图：镜片三层写法“透明镜片、轻微环境反光、可清晰透见双眼”+“头部微侧 15°、镜片不正对光源”+“镜片映出柔和光带而非光点”；镜腿“左右对称、紧贴两侧头部、末端绕过耳后”；材质写具体（板材=醋酸厚框、金属细框、钛合金最稳、TR90 轻薄运动）；金属框补“鼻托贴合鼻梁无悬空”；视线“平视镜头、眼神放松”** — [FlowPix AI 提示词工程](https://www.flowpixai.com/prompt-engineering/yanjingmot-46f3d4.html) · 教程/文章 · 许可标注:未标注
- **#1339 小配件（眼镜、手表、项链、耳环、帽、围巾、鞋、包）只占画面 5% 时，提示要更精确而不是更随意：每类写一句“解剖挂点”（眼镜架在鼻梁并挂在两耳），再配一句逐项列出的“锁定句”防模型顺手改脸；参考图挂点要露出、不能已戴同类** — [DEV Community（dev.to，dlazyai/ecommerce-skills，MIT）](https://dev.to/xiaodong_zhang_bd8dc835b3/when-the-product-is-5-of-the-frame-the-prompt-problem-inverts-1pop) · 教程/文章 · 许可标注:MIT
- **#1352 眼镜要按“可见几何”写而不是写品牌：框形＋材质＋粗细＋鼻梁宽＋镜框与眉的相对位置；保留一点自然反光但双眼必须透得过镜片；验图按固定顺序逐项看（脸→镜圈上下沿→鼻梁接合→镜后眼睛→镜腿入耳→成品尺寸预览）** — [Imagild（imagild.com）](https://imagild.com/en/guides/ai-headshot-glasses-reflections) · 教程/文章 · 许可标注:未标注
- **#1425 “难打的光”四种写法（GPT Image 2 实测 15 例）：暗调人像写“窄暖主光 45° + 很低的冷补光 + 背景落到炭灰而不是纯黑”并要求双眼都可读；彩色滤光片只给侧面和背景、正面留中性补光；戴眼镜要把两只柔光箱放高放远到两侧避开镜片反射路径；深肤色要大面积柔主光＋中性宽补光＋校准白平衡** — [NanoPrompts](https://nanoprompts.org/gpt-image-2/prompt-handbook/portrait) · 实测 · 许可标注:未标注 · 次要子分类:5.1、5.6

### 10.4 帽子与头饰(6)

- **#223 帽子种类速查：休闲/礼帽/职业/民族/节日/动物** — [rin87 帽子のプロンプト集](https://rin87.com/sd-hat-prompt/) · 教程/文章 · 许可标注:未标注
- **#224 帽子戴法与装饰：backwards / tilted / unworn** — [rin87 帽子のプロンプト集](https://rin87.com/sd-hat-prompt/) · 教程/文章 · 许可标注:未标注
- **#405 秋日散步的动作短语：踩落叶、对光看叶子、扶帽、整理围巾** — [Mitsune SD 秋・紅葉プロンプト一覧（動作）](https://mitsune-ai.com/stable-diffusion-autumn-prompts/) · 教程/文章 · 许可标注:未标注
- **#967 帽子出图：帽型写到曲率级（平檐近乎水平 / 预弯檐左右对称下弯约 15–25° 弧线圆滑 / 宽檐 9–11cm 缓坡外展边缘微倾 / 渔夫软檐整体下垂带波浪松弛 / 平顶卡车帽冠硬挺檐 6–7cm），弯檐保真率 31%→84%；檐下必须有阴影：眼部暗一档、下颌仍有环境反光，别写“脸部大面积阴影”** — [FlowPix AI 提示词工程](https://www.flowpixai.com/prompt-engineering/maoxingcj-b3d8e6.html) · 实测 · 许可标注:未标注 · 次要子分类:5.7
- **#1307 帽子“浮在头上/像贴图”的根治：写头发和帽子怎么接触（beret pulled down over the ears, loose hair falling from under it / beanie with the fringe visible at the forehead），让帽子有东西可“坐”；围巾分开处理针法与流苏，复杂系法分两步生成** — [femimg 博客（femimg.com）](https://femimg.com/blog/gloves-scarves-and-hats-in-ai-fashion-images) · 教程/文章 · 许可标注:未标注
- **#1416 帽子图假在“帽子和头发的交界带”而不是帽子本身：发际线被帽檐横切、帽檐在额头上的投影、太阳穴与后颈处头发从帽下“钻出来”这三条边界叠在一起；生成的头发总是比真头发整齐（碎发少、发量均匀、出口像梳过），帽子戴得太高像“搁”在头发上、太低像“硬压”上去** — [Style3D AI](https://www.style3d.ai/blog/why-hat-photos-look-wrong/) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.1

### 10.5 兽耳与尾巴(5)

- **#297 兽耳六词簇：[物种] kemonomimi 锚点 + 负面只写 no human ears** — [Hugging Face NoobAI-XL 讨论区（kemonomimi 测试数据）](https://huggingface.co/Laxhar/noobai-XL-1.0/discussions/1) · 标签表/词频 · 许可标注:未标注
- **#298 尾巴动作词与背面构图的副作用** — [Hugging Face NoobAI-XL 讨论区（尾巴行为标签）](https://huggingface.co/Laxhar/noobai-XL-1.0/discussions/1) · 标签表/词频 · 许可标注:未标注
- **#299 身体兽耳 vs 头箍：cat ears 与 cat ear headband 分开写** — [Mitsune 獣耳・しっぽプロンプト一覧](https://mitsune-ai.com/stable-diffusion-animal-ears-tail-prompts/) · 教程/文章 · 许可标注:未标注
- **#363 动物同框故障表：长出猫耳、猫变多、猫和手融在一起** — [Rinka Illust 动物同框故障表（另参考 Reddit r/StableDiffusion 讨论）](https://rinkaillust.com/prompt-library/guide/animal-pet-prompts/) · 教程/文章 · 许可标注:未标注
- **#647 贴纸能不能真的切：形状要紧凑成一块、避开细长突出物（触角、胡须、细衬线）、白边约 3mm（75mm 贴纸）、出血 2–3mm；提示里写 simple compact shape, no small details** — [Logobundle / Atomm](https://logobundle.app/guides/what-makes-a-good-sticker) · 教程/文章 · 许可标注:未标注

### 10.9 其他/待细分(1)

- **#434 眉形 11 种 + 腮红类型词基本都会变成“脸红”** — [イクログ 顔のメイクに関するプロンプト](https://ikuriblog.com/prompt-regarding-facial-makeup/) · 实测 · 许可标注:未标注

## 13 道具宠物(45 条)


### 13.1 手持物(36)

- **#18 拿持物品：holding + 物品名配对** — [りんかワールド 饰品指南](https://rinkaillust.com/prompt-library/guide/accessory-tags/?lang=en) · 教程/文章 · 许可标注:未标注
- **#161 holding 系道具一览（78 种）与伞扇类** — [イラストプロンプト大全 小物・持ち物](https://illustprompt.com/props) · 教程/文章 · 许可标注:未标注
- **#162 道具先只选一个，并决定“拿着”还是“放着”** — [Mitsune SD 小物・持ち物プロンプト一覧](https://mitsune-ai.com/stable-diffusion-props-prompts/) · 教程/文章 · 许可标注:未标注
- **#163 手持物难度分级：抱>托>握>捏** — [PrompTune（AIイラストの手・指の直し方）](https://promptune.jp/blog/ai-illust-hands-fix) · 教程/文章 · 许可标注:未标注
- **#353 端杯不崩六步：一件物、双手、半身、白杯、热气、手藏到嘴边** — [りんかイラスト カフェのプロンプト](https://rinkaillust.com/prompt-library/guide/cafe-scene-prompts/) · 教程/文章 · 许可标注:未标注
- **#362 和真动物同框：动物写“一种 + 一个位置”** — [Rinka Illust 猫・犬・うさぎと一緒に描くプロンプト](https://rinkaillust.com/prompt-library/guide/animal-pet-prompts/) · 教程/文章 · 许可标注:未标注
- **#364 猫的单独动作与和人物互动的自然语言写法** — [で、AIはなんて？ 猫プロンプト36選](https://ai-nante.com/ai-cat-prompt-list/) · 教程/文章 · 许可标注:未标注
- **#685 虚空派（vanitas）静物的道具清单与摆法：头骨、刚熄灭冒烟的蜡烛、背面打开的怀表或沙漏、凋谢的花、倒空的酒杯、书与乐器；5–8 件、一个方向的光、至少一件会反光的银器或玻璃** — [Geniea](https://www.geniea.com/prompts/baroque-still-life) · 实测 · 许可标注:未标注 · 次要子分类:5.1
- **#907 写实/自然语言模型里的手持道具：别只写 holding a cup，要连“怎么拿、拿在哪、道具对光的反应”一起写——如 cradling a ceramic cup in both hands at chest height, steam rising；长条物、易碎物、袋子各有固定握法，一个人最多拿 2 件** — [Nodaro Docs (Held Prop picker)](https://nodaro.ai/docs/nodes/creative-controls/held-prop) · 教程/文章 · 许可标注:未标注
- **#954 视频道具参考图按镜头需要拆分（Arcloop）：主视图（完整轮廓、盖子比例、把手位置、logo 无遮挡无极端透视）+ 特写与状态变化（螺纹、按钮机构、打开后的内部）+ 手持比例参考（掌心握位）；全部用同一型号同一颜色同一版本的真实照片，混批次会被缝合出不存在的结构；布光可变反射但不能把拉丝金属变塑料** — [Arcloop Handbook](https://arcloop.ai/handbook/en-US/ai-video-prop-design-reference-guide) · 教程/文章 · 许可标注:未标注
- **#1026 手持物不崩五步：holding+物品名写成一个词、只拿一件、能双手就双手、取半身/牛仔镜头、不和手势同用；物品按难度分级** — [Rinka AI Illust](https://rinkaillust.com/prompt-library/guide/holding-item-prompts/?lang=en) · 教程/文章 · 许可标注:未标注
- **#1045 手持商品/道具的握法对照：小瓶侧握（拇指一侧、两三指另一侧）、宽罐掌托、杯罐包握、扁袋捏角、盒子指尖托边；先用同尺寸占位圆柱/方块定手形再换真物，最后只修手与物的接触边，补上指尖压痕和短软接触阴影** — [Rasgo AI Blog](https://www.rasgo.ai/blog/ai-model-hold-product) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5
- **#1078 手持道具要逐指写握法：杯子写“拇指搭杯沿、四指扣把手”，笔写三指握，手机写双手拇指在屏、四指在背；手持物件用 896×1152 竖图、CFG 6.5–8，仍崩就只重绘手部（denoise 0.4–0.6）** — [TheRightGPT](https://therightgpt.com/ai-prompts/image-prompts/stable-diffusion/hands-fix) · 教程/文章 · 许可标注:未标注
- **#1096 场景道具只回答三个问题之一：谁在用、在哪用、解决什么问题；首稿只用一个台面、一个光向、两三件配角道具，主体（产品）保持最大最清晰，并要求真实的接触阴影与反射** — [NanoAIMaker](https://nanoaimaker.com/blog/lifestyle-product-photography) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.7、13.4
- **#1123 手持道具的力学写法：不写“手要好看”而写接触点、受力方向、材料回应和前后遮挡顺序；双手各分一个任务（一手承重、一手控制），从两点捏取到工具、透明物、扣件逐步加难** — [Omid Saffari](https://omidsaffari.com/resources/hands-that-hold-up) · 教程/文章 · 许可标注:未标注
- **#1138 让角色拿东西不崩手：“holding＋物品名”写成一个标签、一次只拿一件；大而形状固定的物件（伞、书、毛绒玩偶）最稳，笔、手机、筷子、针这类细小物件最易崩；用半身或七分身别做手部特写** — [Rinka Illust Prompt Library](https://rinkaillust.com/prompt-library/guide/holding-item-prompts/?lang=en) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.1
- **#1150 珠宝类小道具的“锁定句”：先按金匠的说法写死金属/表面处理/石型与颗数/镶嵌方式，只让模型发挥场景；金属要给一条长高光，佩戴图写明身体部位与裁切** — [Pinitup Blog](https://pinitup.io/blogs/ai-jewelry-photography-prompts) · 教程/文章 · 许可标注:未标注
- **#1177 手持道具按物件选握法：瓶子包握、小管/口红捏握、手机平托、蜡烛罐双手托底；提示词写“哪只手+每根手指落点+物件刚性不变”** — [Sozee（sozee.ai）](https://www.sozee.ai/resources/make-someone-hold-product-ai/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5
- **#1191 关键道具三级分类+锁定描述：剧情道具/角色道具/布景分开管；每个主道具写一段“材质、颜色、相对手的大小、独特特征、绝不能变的点”逐字复制，并在提示里写清“是什么、在哪、怎么拿”** — [AXIS AI Studios Blog（axisaistudios.com）](https://www.axisaistudios.com/blog/how-to-keep-props-and-hand-held-objects-consistent-across-shots-in-ai-vertical-drama) · 教程/文章 · 许可标注:未标注
- **#1205 道具与手的“绑定”：不要写 hands holding cup，要写哪只手、手掌/哪几根指头接触物体哪个部位、物体在两手之间的位置；动作给出物理原因（因拉力身体后仰），道具交互一句话写完** — [PromptsEra（promptsera.com）](https://promptsera.com/flux-1-prompting-guide/) · 实测 · 许可标注:未标注
- **#1226 手持道具的商品图：画面只留手和半截身子不出脸（少一个任务）、写清“一只手托底、另一只手轻触侧壁”、标签与容量完整可见、相对成人手的真实比例、no surface penetration；出图后按四处放大检查：指尖与物体接触、拇指、其余手指走向、接触阴影** — [QuantSlant（quantslant.com）](https://quantslant.com/ai-product-in-hand-perfume-can-headphones-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5
- **#1291 道具要有“出场理由”：一次只写一个主道具，用「主体＋带道具的动作＋材质/状态」把它绑在人物动作上；用道具尺度（tiny teacup / oversized backpack / long wooden staff）调整人物在画面里的感觉** — [Smart Prompt App Guides（smartpromptapp.com）](https://smartpromptapp.com/guides/how-to-describe-props-and-small-objects/) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.2
- **#1323 商品/静物配角道具要“为故事服务”：每个场景只列三到四件配角道具并绑定一个可信的使用情境（晨间浴室、居家书桌、咖啡馆桌面），写清主体是焦点、道具在虚化里，且避免配角道具看起来像随商品附赠的东西** — [Gendia 博客（gendia.ai）](https://gendia.ai/blog/ai-product-shots) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5、2.3
- **#1355 道具是“配角”不是装饰：每件道具都要回答一个关于人物的问题；用“使用痕迹”（半杯咖啡、随手搭的毯子、坐垫压痕）、质感层次（皱亚麻桌布、缺口陶碗、旧书脊）和活物（鲜花、香草盆栽、带梗水果）打破摆拍感；按家居/旅行/街头等题材换道具清单，配色用中性底＋类似色或互补小点缀** — [vvideo Blog（vvideo.co）](https://vvideo.co/blog/lifestyle-photography-props-and-styling) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.4、13.4
- **#1371 不同材质的道具靠不同的视觉线索立住：玻璃先写水位线和折射（高光太多反而盖住水面），铜器靠连续反光表现曲面（锤纹都画成同样白点会像亮片），纸靠边缘厚度、折面和同向小阴影；同一机位一次只换一种材质线索** — [FaxianAI（image.faxianai.com）](https://image.faxianai.com/en/blog/edges-reflections-and-contact-shadows/) · 实测 · 许可标注:未标注 · 次要子分类:5.7
- **#1419 把物件放进“使用场景”时先写接触关系、再写氛围：手对把手、底座对桌面、包带对肩膀、插头对插口——“放在桌上”不如“平底完全贴在桌面、线缆朝后缘延伸”；手要点名具体握点（把手/侧面/盖子/瓶身）而不是“自然的手”，配角道具只要一两件** — [Wizstar](https://wizstar.com/blog/image-to-image-ai-prompts-product-use-case-scenes) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5
- **#1438 手握道具（以 J 形伞柄为例）画坏时先判断这只手“要表达什么”（握住、递交还是示意），再查指尖与手掌的连接、拇指和掌心朝向、手腕接袖口、谁的轮廓在前；重绘遮罩要连同手腕、袖口和伞柄一起带上下文，描述写“动作与关系”而不是只写“正确的手”** — [AI MANGA（a-i-manga.com）](https://a-i-manga.com/en/articles/fix-ai-hands) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5
- **#1485 手持物品按四种握法写：指尖轻捏（口红、耳饰）、单手环握（罐、瓶、杯）、掌心平托（盒、蜡烛）、双手操作（开盒、喷香水）；补真实尺寸和手掌参照（高约 7 厘米、长度小于手掌），防止小物被画成大瓶** — [InkRoom AI](https://inkroom.ai/image/product/handheld) · 教程/文章 · 许可标注:未标注
- **#1501 花束道具要给手一个“真实任务”（看手机、撑伞过马路、整理花茎）而不是正面捧花摆拍；花束放在腰到胸之间、不挡脸、重量是人能拿住的；握法、高度、包装纸、花的重量一起写；花材定情绪（芍药柔、向日葵亮、玫瑰郁金香尤加利适合安静的送礼故事）** — [Dreamina (CapCut)](https://dreamina.capcut.com/ai-image/flower-bouquet-photo) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5、7.1
- **#1541 道具描述按“它是什么→和手比多大（一掌可握/有前臂长）→材质与表面处理→磨损（刃口缺口、握把磨亮）→一个识别记号（刻着缩写的铜牌）”写；结构变了才算新“状态”（剑入鞘/出鞘、表面碎裂、信封拆开）另做一张，被谁拿、放在哪、沾了泥只写进镜头描述** — [SceneMixer](https://scenemixer.com/guides/props-how-to-describe-them-and-when-they-get-a-reference/) · 教程/文章 · 许可标注:未标注 · 次要子分类:13.2、15.1
- **#1557 道具先分三类再放：手持类（杯、手机、瓶、盒，跟着手的握姿走）、大件类（健身器材、家具、行李、自行车，放在人旁边被使用或倚靠）、环境类（桌上的笔记本电脑、架上的蜡烛、角落的植物，人不碰它）；参考图白底、全件不裁、正面＋三分之四两角度，文字补“材质＋颜色＋大约尺寸”** — [ppl.studio](https://ppl.studio/guides/product-props-complete-guide) · 教程/文章 · 许可标注:未标注
- **#1573 小提琴道具按真实持琴手型写：左手手腕伸直、与手背到肘成一直线且不碰琴身，拇指伸直、略在食指后方只露出指板一点，指尖竖直按弦；持弓手拇指弯曲与中指成环、拇指尖抵在弓根处，食指搭在弓杆第一、二关节之间，小指弯曲立在弓杆上方** — [Dyring Music](https://dyringmusic.com/resources/beginning-students/hand-positions/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5
- **#1589 关键道具当“主角道具（hero prop）”管理：先写死轮廓、材质与纹理、尺寸与手持比例、符号与磨损，单独生成一张道具清晰可见的定妆图，之后每个场景都原样复用这段核心描述，只改场景上下文（姿势、角度、天气），并用 PROP_ 标签记录用的是哪版** — [Questas 博客（blog.questas.co）](https://blog.questas.co/ai-style-chains-keeping-characters-locations-and-props-consiste) · 教程/文章 · 许可标注:未标注
- **#1621 手持物品按物件形状选握法：小瓶精华用拇指＋食指＋中指指尖轻捏，水瓶四指包住瓶身、拇指搭在正面，扁平卡片/平板轻捏边缘；不自然的信号是五指全张开都看得见、手掌平且左右对称、物件像飘着、拇指与其他四指同向；机位按物件选俯拍/45°/平视/低角度** — [Photta（photta.app）](https://www.photta.app/ko/resources/in-hand-product-photography) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2、6.5
- **#1637 道具按“位置前缀＋物品描述”分三层写：/held（手直接控制：哪只手、怎么握、物品材质颜色）、/table（放在稳定支撑面上：什么面、怎么放）、/bg（远景装饰）；需要跨镜头一致的道具加独有识别点（银色金属扣、左下角凹痕），背景杂物不写** — [VidVid プロンプトガイド（vidvid.tv）](https://vidvid.tv/ja/vidvid-playbook/consistency) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.2、6.5
- **#1653 道具当“日常习惯的证据”而不是职业符号：选两三件有使用痕迹的小物（磨亮的把手、凉掉的杯子、折痕固定的地图），放在角色视线或手势指向的位置、与轮廓留出空隙，相关物件成组、只给关键道具最强对比** — [High Style Life（highstylife.com）](https://highstylife.com/how-background-objects-suggest-a-character-routine-in-illustration/) · 实测 · 许可标注:未标注 · 次要子分类:6.5、7.3

### 13.2 武器(8)

- **#287 武器道具：一种武器、一种持法、拉远构图** — [りんかイラスト 剣・杖・弓のプロンプト](https://rinkaillust.com/prompt-library/guide/weapon-prompts/) · 教程/文章 · 许可标注:未标注
- **#295 持物写数量：one pitchfork / one scythe + 空手 hand on hip** — [AI見本帳 『ハロウィン仮装』のプロンプト見本（コツ）](https://ai-mihon.com/article/20261004-c07dd3f2) · 教程/文章 · 许可标注:未标注 · 次要子分类:13.1
- **#425 持武器三步型：holding → gripping → aiming a [武器] at [方向]** — [EdgeHUB Stable Diffusionで武器を構えるポーズの作り方](https://highreso.jp/edgehub/stablediffusion/weapon.html) · 教程/文章 · 许可标注:未标注
- **#427 战斗架势 11 种：fighting stance 打底，按武器补“形状词”并把易混武器写进负面** — [AI見本帳『戦闘の構え』のプロンプト見本 11通り](https://ai-mihon.com/article/20260923-86a343db) · 教程/文章 · 许可标注:未标注
- **#428 武器负面不要写武器名：只写“变多/折断”类词，用 one sword 控数量** — [AI見本帳『武器』のプロンプト見本 11種](https://ai-mihon.com/article/20261008-8458836c) · 教程/文章 · 许可标注:未标注
- **#880 角色与物件互动姿势（Tsubaki.3）：乐器用“物件标签 + playing ○○ + 表情”三组（piano, playing piano / guitar, playing guitar, playing instrument, foreshortening）；武器类一律加 foreshortening——弓 bow (weapon), arrow, aiming；剑指镜头 aiming at viewer, pointing melee weapon；巨剑用 planted sword, hands on hilt 最稳** — [PixAI Blog](https://blog.pixai.art/en/sirices-handy-guide-to-character-and-object-poses-with-tsubaki-3/) · 教程/文章 · 许可标注:未标注
- **#1064 道具三步：先定用途（读书/工作/旅行/战斗）→ 再写持法或放法（道具名本身不保证拿在手上，要用 holding_xxx 表达手与物的关系）→ 先确认一件道具的形状和握法再加第二件；易混词要区分：bow_(weapon) vs 蝴蝶结 bow、camera 道具 vs 机位** — [METACAMP：ABYSS](https://meta-camp.net/props-equipment-prompt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:13.1
- **#1240 持剑/持武器先写“遮挡顺序”而不是只写 holding a sword：指名哪只手、掌心朝向、拇指位置、可见几根手指、护手在拳头后方、剑柄笔直穿过拳头；单手握剑柄从小指侧出、双手握是同一根柄上两个分开的接触点** — [MagicBoat（magicboat.net）](https://www.magicboat.net/mobile/en/blog/ai-anime-sword-grip-repair) · 教程/文章 · 许可标注:未标注

### 13.3 食物与饮品(1)

- **#259 脸上沾食物与食物小道具：cream on face / crumbs** — [で、AIはなんて？ 食べる・食事シーンのプロンプト一覧（食べ物との位置関係）](https://ai-nante.com/eating-prompt/) · 教程/文章 · 许可标注:未标注

## 15 提示词结构与技巧(97 条)


### 15.1 整体结构与顺序(53)

- **#22 Civitai 官方入门：提示词三段式结构** — [Civitai Education](https://education.civitai.com/civitais-prompt-crafting-guide-part-1-basics/) · 教程/文章 · 许可标注:未标注
- **#62 Crody 六段式提示词结构 (Illustrious/NoobAI)** — [note.com Crody 公开文章 (无明确许可，仅摘要)](https://note.com/crody/n/nd11513bd8b48) · 教程/文章 · 许可标注:无明确许可(仅摘要/链接) · 次要子分类:17.2
- **#136 一个姿势+一个表情原则与身份标签栈** — [Promgrammer Character Expression Tags Guide](https://www.promgrammer.com/en/guides/character-tags) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.8、7.1
- **#225 Illustrious/Animagine 标签顺序与 77 token 截断** — [note kazumu Illustrious/Animagine Prompt Guide](https://note.com/kazumu/n/n6390a899bdce?hl=en) · 教程/文章 · 许可标注:未标注 · 次要子分类:17.2、18.1
- **#361 背景句子模板的用法：时间段词要换掉，背景压过人物就删形容词** — [なないろ note 背景・シーンプロンプト180選](https://note.com/nonb0716/n/n09a043737220) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.2
- **#389 FLUX 提示词填空表：每行选一个短语按顺序拼** — [fluxnote Flux Prompts guide](https://fluxnote.io/guides/flux-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3
- **#462 编辑指令三段式：目标→改成什么→保留清单；不写保留句时同色物件会被连带改色** — [Layer Help Prompt FLUX for image editing](https://help.layer.ai/articles/1419455313-prompt-flux-for-image-editing) · 实测 · 许可标注:未标注
- **#463 Kontext 常见翻车与对策：用 change/replace 代替 transform，用具体描述代替 she/it** — [ComfyUI Docs FLUX.1 Kontext Pro and Max Image Editing](https://docs.comfy.org/tutorials/partner-nodes/black-forest-labs/flux-1-kontext) · 教程/文章 · 许可标注:未标注
- **#466 FLUX JSON 结构化提示：scene / subjects[] / style / technical / colors 五块管多人与位置** — [black-forest-labs/skills json-structured-prompting.md（MIT）](https://github.com/black-forest-labs/skills/blob/master/skills/flux-image-best-practices/rules/json-structured-prompting.md) · 教程/文章 · 许可标注:MIT · 次要子分类:8.1
- **#481 Qwen Image 2：LLM 编码器读自然语言，一般图 1–3 句，文字逐段加双引号并各写样式** — [fal How to Use Qwen Image 2](https://fal.ai/learn/tools/how-to-use-qwen-image-2) · 教程/文章 · 许可标注:未标注
- **#483 Qwen 官方改写提示词的写法：一句开场定媒介风格主体，再用 8–14 个位置短语从边到角“走一遍画面”** — [QwenLM Qwen-Image-2.1 prompt_rewrite system_prompt_t2i（license: Other，仅记要点）](https://github.com/QwenLM/Qwen-Image-2.1/blob/main/prompt_rewrite/prompts/system_prompt_t2i.txt) · 教程/文章 · 许可标注:未标注
- **#498 黏土风七段公式与角色一致性：媒介→主体→手作证据→布景→光→相机→排除；视频写 on twos 约 12 张/秒** — [Miraflow 22 AI Claymation Prompts（公式与一致性）](https://miraflow.ai/blog/ai-claymation-prompts-clay-stop-motion-images-videos-2026) · 教程/文章 · 许可标注:未标注
- **#510 Z-Image Turbo 六段公式与写实词汇：主体→场景→构图→光→单一风格→正向约束，一个相机词配一个胶片/光线词** — [Fliki Z-Image Turbo Prompting Guide](https://fliki.ai/blog/z-image-turbo-prompting-guide) · 教程/文章 · 许可标注:未标注
- **#512 电商白底主图模板：上传参考图后写 3/4 角度、左上柔光箱+右侧补光、贴地接触阴影，并逐项锁定不能改的商品细节** — [photoshootapp/product-photoshoot-prompts（GitHub，license 未确认）](https://github.com/photoshootapp/product-photoshoot-prompts/blob/main/README.md) · 仓库 · 许可标注:未标注 · 次要子分类:2.2、5.6
- **#518 AI 像素画后处理：模型只会出“像素风”图，要大图生成→最近邻缩小→量化到具名调色板；尺寸与调色板对照** — [ianlintner AI Pixel Art & Tile Map Generator - Prompt engineering](https://ianlintner.github.io/ai-pixel-art-image-generation/reference/prompt-engineering/) · 教程/文章 · 许可标注:未标注
- **#542 移轴微缩五层结构：主体与地点 → 高度与俯角 → 对焦带描述 → “像模型”的比喻 → 饱和色与时段；常见弱提示的改写对照** — [NanoPrompts: AI Tilt-Shift Photography Prompts](https://nanoprompts.net/articles/ai-tilt-shift-photography-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2
- **#547 角色三视图是“规格书不是拼贴”：先定一份固定描述 + 不可变清单，先批准正面，再分别生成侧面、背面并对齐拼版** — [Elser AI Blog: AI Character Turnaround Prompts](https://www.elser.ai/blog/ai-character-turnaround-prompts-front-side-back-views) · 教程/文章 · 许可标注:未标注
- **#568 Imagen 文字与参数化：图内文字 25 字符以内、最多 3 个短语；用 {变量} 模板让用户从菜单填；Imagen 4 端点已于 2026-08-17 关停** — [Google AI for Developers: Imagen 模型页 / Imagen 提示指南](https://ai.google.dev/gemini-api/docs/models/imagen) · 实测 · 许可标注:未标注
- **#593 超现实主义：单写 surreal 几乎不起作用——要写出“哪一个东西不可能”以及“周围哪些保持写实”，只放一个奇点** — [Frame TV Artist Blog: Surrealism Prompts](https://www.frametvartist.com/blog/surrealism-samsung-frame-tv) · 教程/文章 · 许可标注:未标注
- **#596 成套卡牌（塔罗）一致性：边框、编号、标题用固定版式合成，不让模型每张重画；提示分“常量块 + 卡牌块 + 技术块”** — [Oraclely Journal: Consistent AI Tarot Deck Design](https://oraclely.com/blog/consistent-ai-tarot-deck-design) · 实测 · 许可标注:未标注
- **#697 铜版雕刻（copperplate engraving）：所有明暗都只能由线组成——亮处留纸色、中间调一组平行线、暗部交叉线、最深处菱形交叉；每条线要“入刀细、中段粗、收刀尖”，不能有实心黑和等宽数码线** — [Visual Sandbox](https://visualsandbox.com/techniques/print/print-processes/etching-engraving/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.7
- **#763 埃舍尔式画面两条路：不可能建筑要“渲染完全写实、只有空间逻辑是错的”（彼此矛盾的楼梯、多方向重力、互相矛盾的投影）；互锁镶嵌图要写 Escher tessellation 加“每个形体完整、与邻居严丝合缝、无缝无叠”，并选圆润好变形的题材** — [pokanop AI Prompts / Sogni creative agent skill docs](https://pokanop.github.io/ai/prompts/images/styles/fine-art-surreal/impossible-architecture-escher/) · 实测 · 许可标注:未标注
- **#913 图生视频四段模板：保持（Keep … unchanged）/ 只动什么（Animate only [motion target] with [motion intensity]）/ 镜头与时长（slow push-in、subtle pan、fixed camera；4–5 秒循环）/ 禁止项（no new objects, no face change, no distorted hands）** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/image-to-video-ai-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#931 GPT Image 2 图库提示的段落结构（CreateIO 约 250 页合并）：①主体+场景+动作 ②表情情绪 ③发型/皮肤/服装 ④环境与光源 ⑤光比与调色 ⑥机位与镜头参数，再附 Optional add-ons；可替换处写成 {argument name="subject" default="…"} 占位；文字用 label that reads "{brand name}" 引号指定** — [CreateIO.ai Showcase](https://createio.ai/showcase/rainy-bus-window-portrait-1131) · 教程/文章 · 许可标注:未标注 · 次要子分类:7.1
- **#939 Veo 3 带原生音频的视频提示四段式：[场景] + [人物/动作] + [镜头运动] + [Audio: …]，30–60 词出约 8 秒；音频分 ambient（birds chirping, distant traffic）/ foley（footsteps on wooden floor, fabric rustling）/ music / 对白 She says: "…" (warm friendly tone)** — [aiofm.info](https://aiofm.info/en/guides/veo-3-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5
- **#948 “手机随拍真实感”图库模板（OpenNana）：①字段式方向卡 Scene direction / Clothing direction / Temperament labels / Face details / Hairstyle direction / Line key points / Camera direction；②同一人三联竖拍 triptych：Preserve her recognizable identity…，再分 FIRST / SECOND / THIRD PHOTO 三个时刻各写机位；③机顶闪光快照：on-camera flash, slight grain, soft shadow on the wall + 场景小物（white corded phone partially visible）；④CCD / iPhone snapshot / mirror selfie 用 JSON 的 mirror_rules 说明是否镜像** — [OpenNana Awesome Prompt Gallery](https://opennana.com/awesome-prompt-gallery/authentic-vertical-triptych-smartphone-selfies-young-woman) · 教程/文章 · 许可标注:未标注
- **#950 图生视频瑕疵诊断表 + 循环与长镜头规则（SpicyFrame / imageat Wan 3.0 合并）：脸漂移←大转头/脸太小/混合参考/片段太长→更小动作、清晰正脸主图、先测 5 秒；手崩←参考图手被遮或要求复杂接触→hands resting still + locked camera；服饰图案变化←裁切或冲突参考；循环选可重复的动作并在剪辑里找接点；Wan 3.0 一个镜头一个目标、动作按时间顺序、用物理动词指挥镜头、i2v 只写运动不写外观** — [SpicyFrame Guides](https://spicyframeai.com/guides/fix-ai-image-to-video-artifacts) · 教程/文章 · 许可标注:未标注
- **#959 “涂鸦手账”照片编辑风（plog / annotated photo diary）：原照主体不动，只叠四层白色手绘——①人或物周围细而略不齐的白色轮廓线 ②引导视线的小箭头、虚线、曲线 ③日记式一句手写短语 ④留白，书写克制** — [りんかイラスト AIニュース (rinkaillust.com)](https://rinkaillust.com/prompt-library/news/ai-news-doodle-journal-photo-prompt/) · 教程/文章 · 许可标注:未标注
- **#982 转场分两类：剪辑里做（硬切、交叉溶解、黑场、两个已完成片段之间的过渡）vs 生成里做（变形 morph、跨切的甩镜 whip pan、形状/运动延续的匹配剪辑、首尾帧过渡）；morph 要点名两主体的“共享锚点”（圆→圆、漩涡→漩涡、向上运动接向上运动），没有锚点就成糊溶解；whip pan 要明说快（Kling 偏爱慢摇），峰值处重运动模糊，剪点放在模糊峰值** — [LzyPrompt Blog](https://lzyprompt.com/blog/ai-video-transitions-prompts-guide/) · 教程/文章 · 许可标注:未标注
- **#1053 SDXL 提示词顺序实测（Juggernaut XL，4 组同种子）：同样 11 个短语只换顺序，4 组全部变图；主体在前 4/4 保住钴蓝花瓶，风格在前 3/4；结论是顺序有影响但不是“前面的词一定赢”，把主体+动作+必须出现的物体放在一起写在最前** — [Stable Diffusion Online Model Lab](https://stablediffusion.online/blog/does-prompt-order-matter-sdxl) · 实测 · 许可标注:未标注 · 次要子分类:15.2
- **#1085 蒸馏模型（Z-Image Turbo 等）没有负面词字段：把提示词写成一份“创作简报”——画面类型与构图 → 主体与动作 → 环境 → 光与配色 → 单一风格锚点 → 约束直接写进正面（sharp focus、clean background、natural hands、no watermark）** — [AIReiter](https://aireiter.com/blog/z-image-turbo-prompt-guide) · 实测 · 许可标注:未标注 · 次要子分类:15.2、18.2
- **#1107 把「姿势、表情、视线」拆成三个独立字段写，构图再单列；视线别默认给镜头，用 downward, unfocused 这类“失焦”写法让人物像在思考而不是摆拍** — [Prompts Grid](https://promptsgrid.com/en/blog/ai-pose-expression-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4、6.1
- **#1145 FLUX.2 官方四段结构 Subject＋Action＋Style＋Context 与优先级（主体→关键动作→关键风格→必要环境→次要细节），10–30/30–80/80+ 三档长度；hex 色码挂在具体物件上，多参考图逐张写明用途** — [AI Tool Blog](https://aitool-blog.com/flux/guides/flux-2-prompt-guide/) · 教程/文章 · 许可标注:未标注
- **#1229 词序要不要讲究看模型：CLIP 系（SD1.5/SDXL，77 token 上限）靠前的词权重大、超长会被截断，主体必须前置；T5/大语言模型编码器（SD3.5、FLUX）基本按语义理解，自然语序就行；风格放最前则风格主导、主体放最前则主体主导；安全默认顺序：主体动作→场景→光→机位/风格** — [C.W.K. Creative Works of Knowledge（creativeworksofknowledge.com）](https://www.creativeworksofknowledge.com/en/cwk-quests/generative-media-foundations/prompting/lesson3/) · 实测 · 许可标注:未标注 · 次要子分类:2.2、15.2
- **#1292 中文提示词六步公式（主体→场景→构图→光线→风格→氛围）：只写看得见的名词，生僻词用括号补外观，把“不要……”改写成“是……”，比例按发布平台先定，中英混写时同一要素只表达一个方向** — [Pickshot 博客（pickshot.ai，中文）](https://pickshot.ai/zh/blog/prompt-guide-native-language) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4、15.2
- **#1306 编辑指令固定四段顺序：主体（谁/哪块）→一个改动（一个动词短语）→保留清单（按“最易漂移到最宽容”排：身份→发型→姿势→光线→背景色调）→风格护栏（匹配光向、柔和投影、不加新文字）；改动和保留不要写在同一句** — [Nano Banana 博客（nano-banana.live）](https://www.nano-banana.live/blog/prompt-structure-precise-ai-image-editing.html) · 教程/文章 · 许可标注:未标注
- **#1325 “先提到的在左边”是模型的系统偏差（Order-to-Space Bias）：不写位置词时，提示里先出现的实体多半被画在左边、编辑时动作也默认给左边那个；所以左右关系、谁对谁做动作必须明说，别靠书写顺序** — [arXiv 2603.03714（Order Is Not Layout）](https://arxiv.org/abs/2603.03714) · 教程/文章 · 许可标注:未标注
- **#1341 “提示被截断”实测：148 个 CLIP token 的长提示，把两个关键细节（左下角小红伞、招牌文字 OPEN）从句尾挪到句首后，FLUX.1 dev 和 SD3.5 Large 的伞都出现了，但位置仍不对——前置提高“出现率”不提高“位置精度”；CLIP 路径以 77 token 为警戒线，T5/LLM 编码器 150–250 token 为宜** — [OhWX（ohwx.ai）](https://ohwx.ai/why-ai-image-prompt-gets-cut-off-token-limits-tested/) · 实测 · 许可标注:未标注
- **#1372 带字海报把提示写成“文案清单”（copy deck）：每段文字加引号并配位置与字号、写明不要其他文字、关掉自动扩写（会改文案）；先挑构图最好的草稿，错字用蒙版局部重绘只改那一行；定稿文字后再放大，固定文字（法律行、logo）直接合成不生成** — [NodeTool（nodetool.ai）](https://nodetool.ai/blog/ai-poster-with-accurate-text) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4、16.2
- **#1387 道具“液化”（换镜头就变形、钥匙齿变、杯子多出把手）的对策：先单独做一张道具设定图（正面/侧面/等轴测、白底），再拿它当参考出场景；提示里用“刚性材质锚＋手与道具的接触约束＋环境光”三段写，材质词要硬（solid die-cast iron、brushed steel、tempered heavy glass），不要只写 metal/wood** — [Montagea（montagea.com）](https://montagea.com/blog/physics-of-prop-continuity-ai-video/) · 教程/文章 · 许可标注:未标注 · 次要子分类:13.1
- **#1434 能扛住换模型的提示词按固定六层排：主体→动作→环境→光→机位→约束；风格词别写进主体从句（“a cinematic woman”不是一个人）；换模型时冻结原文不调词，看每个模型丢掉的是哪一层，只修最早移动的那一层；身份锁不住时停止加形容词、改用参考图** — [PicX Studio Blog（picxstudio.com）](https://picxstudio.com/blog/prompt-structure-that-survives-model-swaps) · 实测 · 许可标注:未标注 · 次要子分类:2.2
- **#1466 整套穿搭别只列单品：给每件编号并在括号里写穿法（半解扣、塞进裤腰、袖子卷起、系在腰上），最后单独一行写“Layering Order: (1) -> (6) -> (2)”说明谁压在谁上面，像造型师给穿衣助理的清单；翻转层叠顺序同 seed 对比可验证模型是否在读顺序** — [Fervor Creative AI（fervorcreativeai.com）](https://fervorcreativeai.com/articles/garments2look-ai-outfit-try-on-numbered-layering-prompt/) · 实测 · 许可标注:未标注 · 次要子分类:4.6、15.2
- **#1508 年龄要当“保持项”而不是“造型项”：只给年龄段（如 41–50）时模型会画“这个年龄段该有的样子”，凭空加颈纹；反过来 polished / flawless / professional headshot 这类词自带“更年轻”的隐含年龄，会把人磨小十岁；修图时写“保持年龄与面部结构”，并避开硬侧光和模糊参考图** — [CMeIn Blog](https://cmein.com/blog/ai-photos-are-ageing-you) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、19.1
- **#1518 锁定种子、一次只改一处来找“哪两句在打架”；提示按 故事瞬间→前景→中景主体→背景→机位（站在哪、被什么挡、多高）→光（画面内可解释的光源，降一档曝光保留暗部）→颜色（主/辅/一个点缀）→只选一种质感 的顺序拼成 120–180 词一段；写“快门按下那一刻看到的结果”，不写过程** — [SeerLooper](https://seerlooper.com/en/resources/ai-image-prompt-six-rules/) · 实测 · 许可标注:未标注
- **#1523 “塑料皮”不是靠写 pores 或 realistic skin 修，而是点名 4–6 个“带位置的瑕疵”（鼻翼泛红、下巴一颗小痘、眼下淡紫、下颌细绒毛、嘴唇干）＋掠射光；已有好图只做一次“皮肤/眼睛/头发”三段修复并锁定身份与调色，然后停手** — [Waviboy](https://www.waviboy.com/guides/realistic-ai-skin-prompt) · 教程/文章 · 许可标注:未标注
- **#1558 CLIP 系模型只读前 75 个 token：主体写最前、风格放第二槽，整条控制在 20–45 token；让聊天机器人“扩写”的 84 词长段落实测 107 token，配色、光线、构图全掉在截断线后；华丽词更贵（chiaroscuro 4、bioluminescent 5、16:9 也占 4）** — [Roo’s Newsletter（beehiiv）](https://roo.beehiiv.com/p/ai-art-prompts) · 实测 · 许可标注:未标注 · 次要子分类:2.4、5.7
- **#1574 “图反推提示词”只是估计不是还原：先定目标模型再选输出格式（自然句/MJ 参数/SD 标签＋负面/JSON），出稿后逐行对图核查——删掉编造的画家、机型、地点与 CLIP Interrogator 的噪声词“arafed”，改正颜色和画幅比，补上漏掉的道具与姿势，再一次只改一处对比** — [CPN Tech（cpntech.com）](https://www.cpntech.com/image-to-prompt/) · 实测 · 许可标注:未标注 · 次要子分类:2.4、5.1
- **#1588 多人画面把提示词分成 [Scenery]/[Interaction]/[每人一块]/[Camera] 四段：Interaction 是语义中心，写谁发起、谁回应、各自注意力在哪、关系是互相还是回避；每个人的外貌、服装、表情、姿态单独成块防串属性；描述互动比逐关节摆姿势更有效** — [Fleymen（gist.github.com）](https://gist.github.com/Fleymen/5adc2ff0b48dfb6b52ba31c70e7fb6cb) · 仓库 · 许可标注:未标注 · 次要子分类:6.1、6.6
- **#1604 两人同框的黄金顺序“[画质]＋[整体背景]＋[第1人特征·位置]＋[第2人特征·位置]＋[禁止事项]”：SD 用 BREAK 分段并写“左边的女性/右边的女性”，颜色绑在材质上（蓝色布衣、红色金属铠甲）；Nano Banana 不认 BREAK，要写成句子：上下/左右位置、In contrast 强调对比、并明写 clear physical gap between their bodies 防止肢体融合** — [Pのアトリエ（tetsucafe.com）](https://tetsucafe.com/2025/10/12/%e3%80%90%e7%94%bb%e5%83%8f%e7%94%9f%e6%88%90ai%e3%80%91%e8%a4%87%e6%95%b0%e3%82%ad%e3%83%a3%e3%83%a9%e3%82%af%e3%82%bf%e3%83%bc%e7%94%9f%e6%88%90%e3%81%ab%e3%81%8a%e3%81%91%e3%82%8b%e5%8d%98%e8%aa%9e/) · 实测 · 许可标注:未标注 · 次要子分类:5.7
- **#1606 德语提示词指南的五块结构“主体→动作/情境→风格→光与情绪→技术（机位、焦段、画幅、细节度）”，重要词放前；常见五错：形容词堆十五个、近景和远景同写、风格写在主体前、不固定种子盲目重抽、写在世艺术家名或商标；改图用“固定种子只改一个变量”的循环** — [kotsch.tech（news.kotsch.tech）](https://news.kotsch.tech/de/ki-bild-prompts-aufbau-techniken-2026) · 实测 · 许可标注:未标注
- **#1622 中文生图九段公式“主体＋场景＋卖点＋风格＋构图＋光影＋材质＋色彩氛围＋排除项”：主体写到具体款式材质（“一支红色哑光口红、金属外壳”而非“口红”），卖点靠构图和场景体现而不是让模型写字，标题价格后期人工排版，要商品一致就上传参考图** — [栖影AI（qiyinghub.com）](https://qiyinghub.com/blog/ai-image-prompt-formula/) · 教程/文章 · 许可标注:未标注
- **#1630 图像编辑提示词三段式“改什么＋保留什么＋约束”，一次只做一个目标（祛痘→光线→背景分多轮）；效果不对时不要越写越长，而是针对失败点加一句具体约束（皮肤塑料感→“保留自然肤质纹理”），避免“更真实一点”这类空形容词** — [Workstyle Evolution 生成AI（gai.workstyle-evolution.co.jp）](https://gai.workstyle-evolution.co.jp/2026/06/14/flux-kontext-photo-editing-guide/) · 教程/文章 · 许可标注:未标注
- **#1661 Qwen Image 2 参数特性：提示词上限 800 字符、文生图只支持 1:1/3:4/4:3/9:16/16:9 五种比例（2:3、3:2、21:9 仅编辑模式），单张参考图编辑；擅长图内结构化文字，先列文字块、要出现的字符串全部加引号、风格描述从简** — [Jantaris（jantaris.com）](https://jantaris.com/models/qwen-image-2) · 教程/文章 · 许可标注:未标注

### 15.2 权重与括号语法(29)

- **#75 tag-skill：SD 语法 AND / [a|b] / [from:to:step] / BREAK** — [GitHub 1756141021/tag-skill (MIT)](https://github.com/1756141021/tag-skill) · 仓库 · 许可标注:MIT
- **#76 tag-skill：权重逻辑与画面稳定性** — [GitHub 1756141021/tag-skill (MIT)](https://github.com/1756141021/tag-skill) · 仓库 · 许可标注:MIT
- **#77 tag-skill：OC 按视线路径拆散 + 位置即隐性权重** — [GitHub 1756141021/tag-skill (MIT)](https://github.com/1756141021/tag-skill) · 仓库 · 许可标注:MIT
- **#387 FLUX 读整句而不是关键词：主体放最前，权重语法无效** — [fal How to Use FLUX AI](https://fal.ai/learn/tools/how-to-use-flux) · 教程/文章 · 许可标注:未标注
- **#491 FLUX.2 文字渲染五要点：引号包住原文、写位置、写字体风格、写字号层级、品牌色用 hex** — [Black Forest Labs Prompting Guide - FLUX.2 [pro] & [max]](https://docs.bfl.ml/guides/prompting_guide_flux2) · 教程/文章 · 许可标注:未标注
- **#528 Ideogram 3.0 写法：纯自然语言、无权重和 --参数、重点放前面；用风格时关掉 Magic Prompt** — [Ideogram Docs Prompting Basics](https://docs.ideogram.ai/prompting/prompting) · 实测 · 许可标注:未标注
- **#632 A1111 提示词编辑 [from:to:when]：采样中途换词——when 为 0–1 小数按步数比例，整数按步数；[to:when] 中途加入、[from::when] 中途移除；先画构图再换细节** — [AUTOMATIC1111 stable-diffusion-webui Wiki（AGPL-3.0）](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features) · 教程/文章 · 许可标注:AGPL-3.0(仅记链接/要点) · 次要子分类:2.4、17.4
- **#638 马赛克（mosaic）：写材质（玻璃/陶瓷/石/金箔玻璃）、镶片大小形状、灌缝颜色与宽度、观看距离，最关键是“andamento”——镶片的排列行沿主体轮廓流动** — [PromptAtlas / Director's Lookbook](https://promptatlas.co/prompts/mosaic-art-prompt) · 教程/文章 · 许可标注:未标注
- **#667 Q 版（chibi / super deformed）不崩：chibi 单写会被“正常比例”拉高，要同时写 big head、short arms、short legs、round face；big head 权重只到 1.1–1.2，背景简单、颜色少** — [Rinka Illust Prompt Library](https://rinkaillust.com/prompt-library/guide/chibi-deformed/) · 教程/文章 · 许可标注:未标注
- **#689 Kolors（可图，快手）：中英双语输入、擅长中国特色内容与中英文字渲染；代码 Apache-2.0，但权重仅对学术研究完全开放，商用需填申请书向快手登记** — [Hugging Face / Kwai-Kolors](https://huggingface.co/Kwai-Kolors/Kolors) · 标签表/词频 · 许可标注:未标注
- **#921 手办化/玩偶化（Gemini / ChatGPT 图像编辑）：painted 1/7 scale figure + transparent acrylic base + desk + packaging box（no logo, no trademark, no text）+ keep the same face and clothing；毛绒版 plush toy, felt texture, stitched seams；粘土版 visible clay texture** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/figure-ai-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#924 WebUI / ComfyUI 语法速查：(word)=×1.1、((word))=×1.21、[word]=÷1.1、(word:1.5)；BREAK 大写开启新 75-token 块（小写无效）；AND 大写=composable diffusion 合成两场景；[from:to:when] prompt editing 中途换词；ComfyUI 里 BREAK 不生效时拆成两个 CLIP Text Encode + Conditioning (Concat)** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/prompt-symbols-guide) · 实测 · 许可标注:未标注
- **#956 宠物照片编辑的“身份保持”句：Using the uploaded photo of me and my dog… Keep my face, my dog's face, my dog's breed, colours and markings exactly the same；场景清单 matching street-style outfits、holiday card by the tree、glossy magazine cover、Renaissance double portrait as nobility、golden hour beach walk、dog as ring bearer；宠物单独：royal portrait、studio portrait、costume、dog as a human** — [DogPrompt](https://dogprompt.com/prompts/dog-and-owner/) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.3
- **#981 视频变速/慢动作写法：变速五件套 = 动作（白话先写）+ 可见触发点（落地、碰撞、溅水）+ 变速方向（正常→慢 / 慢→正常 / 正常→定格）+ 慢段揭示什么（火花、水、布料、尘）+ 镜头与 one unbroken shot；别只写“speed ramp”或“slow motion”——会变成漂浮无重量或卡顿；写成 high frame rate slow motion, 120fps, smooth fluid, weighty with momentum** — [LzyPrompt Blog](https://lzyprompt.com/blog/speed-ramp-freeze-frame-ai-video-prompts/) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.1
- **#988 视频特效要写成“物理事件”而非后期术语：主语 + 动词（the glass vase cracks and bursts outward into shards / her silhouette breaks apart into fine golden dust that drifts upward / small flames catch along the edge of the paper and spread / water rises quickly from the floor, rippling around the chair legs / a beam of light sweeps across the room）；一个片段只放一个事件（火+雨、碎裂+溶解会糊）；有运镜预设时提示里不写镜头语言** — [Dreamdrive Learn](https://www.dreamdrive.ai/learn/higgsfield/higgsfield-prompting-tips-for-vfx/) · 教程/文章 · 许可标注:未标注
- **#994 海报/传单文字层级“三带”写法：先版式、再文案、最后风格——Title band（一行主标题，引号写原文 + 字重与位置：bold sans title at top, high contrast，别和口号挤一起）→ Mid rows（2–4 行事实：日期、地点、价格、嘉宾，每行在提示里单独写）→ Footer（网址/品牌/单个 CTA，小字安静色，远离照片主体）；早写画幅；“Epic jazz night poster, cinematic, neon, ultra detailed”只会把氛围涂满每个像素，标题扭曲、日期漂浮、页脚淹进颗粒** — [PromptMake Blog](https://promptmake.net/blog/readable-text-hierarchy-ai-image-prompts) · 教程/文章 · 许可标注:未标注
- **#999 Kling 4.0（2026-10-15 上线：单次 3–30 秒、提示上限 8000 tokens、最多 10 个关键帧与 15 个 Omni 参考、立体声同出、720p/1080p/4K）30 秒长镜头六块写法：①Header [Kling 4.0 · 30s · 16:9 · one take] ②Subject & world（人物外观+服装+一个标志细节，之后逐字复用）③Style & light（一个方向胜过一堆形容词）④Timeline 0–8s / 8–16s / 16–24s / 24–30s（3–5 拍，每拍=发生什么+镜头怎么动）⑤Sound ⑥Constraints（no cuts, consistent face and outfit, no on-screen text, natural physics）** — [drawcue](https://drawcue.com/kling-4-prompts/) · 教程/文章 · 许可标注:未标注
- **#1129 提示词强调的正确顺序：先调语序→再删冲突句→再换更具体的词→最后才加权重（只给 1–2 个名词短语加 1.1–1.4）；Midjourney 的 :: 分段权重与 SD 括号权重的可用范围不同，测试必须固定种子** — [trendingprompt](https://trendingprompt.org/blog/prompt-weighting-and-emphasis/) · 实测 · 许可标注:未标注
- **#1198 权重三件事：括号叠到第三层基本过拟合、(word:1.3) 数值权重只在支持的工具里生效（否则被当成字面字符）、词序本身就带隐性权重——加了权重仍无效先查是不是被埋在后面；一次只调一个词** — [FaxianAI Blog（image.faxianai.com）](https://image.faxianai.com/en/blog/prompt-weight/) · 实测 · 许可标注:未标注
- **#1215 权重语法速查：(tag:1.2) 最可读，() ×1.1、(()) ×1.21、[] ×0.91，NovelAI 的 {} 约 ×1.05 且在 WebUI 里无效；安全区 0.8–1.4、1.5 以上易崩；一张图一个主元素 1.3、配角 1.1；BREAK 放在角色特征与背景之间防串色** — [Rinka AI Illust（rinkaillust.com）](https://rinkaillust.com/prompt-library/guide/prompt-weight-syntax/?lang=en) · 教程/文章 · 许可标注:未标注
- **#1246 汗水描述词对比测试：sweaty skin（2 token）已能稳定出光泽、集中在锁骨到上胸；glistening with sweat 与之几乎无差别；想控制出汗位置就写部位（sweat dripping from forehead and neck），水珠和湿发会集中到指定部位** — [Kawaii Prompt Lab（kawaiipromptlab.com）](https://kawaiipromptlab.com/en/tips/sweaty-skin-descriptor-test/) · 实测 · 许可标注:未标注
- **#1356 “multi view”是增加人数的魔法词：会出 3–6 个同一角色的设定图；只要单人就别写它、改写具体视角（front view/side view/back view/three quarter view）＋solo；想要正好 2 个视角写 character reference sheet, 2 views, same character, front view and back view，并在负面写多人词** — [kyo-ju_game 的问答博客（kyouju-pc.hatenablog.jp）](https://kyouju-pc.hatenablog.jp/entry/2026/03/16/152825) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.2、16.1
- **#1388 提示词不是可移植的语言：权重括号是各 UI 自己的解析规则（Diffusers、A1111、ComfyUI 算法各不同，Midjourney 的 --no 等于 −0.5 权重且逐词拆开），负面提示需要模型架构有第二路文本条件（FLUX.2、GPT Image 2 没有），种子只在同模型同工具同 GPU 同分辨率内可复现——把提示库当成钉住三个版本的“配置”** — [BestAIWeb（bestaiweb.ai）](https://www.bestaiweb.ai/negative-prompts-weight-syntax-and-seed-reproducibility-the-hard-technical-limits-of-image-prompting/) · 实测 · 许可标注:未标注
- **#1420 “效果不明显”时先只调语序、再考虑加权：同 seed 同参数只换逗号要素的先后，前面的元素会抢画面面积和主色调、后面的不是消失而是降级为细节；把本轮最想强调的词插到主体/人数标签之后的“优先席”，再不够才用 1.1–1.2 轻权重，1.3 以上是最后手段** — [selesteia AI](https://prompt.selesteia.com/articles/prompt-word-order-same-words-different-result) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.1
- **#1454 出图“时好时坏”先查是不是真的同一条提示词：给提示词建版本档案（原文一字不改、模型、比例、分辨率档、张数、参考图、成图编号、结论），跑一版基线 V1，之后每轮只改一个变量、同样出 4 张比较，赢了入库成新基线、输了也留行写原因；“稳定量产线”和“找惊喜探索线”分开** — [Flux Art 官方博客（flux-art.net）](https://flux-art.net/blog/zh/guides/ai-chu-tu-xiao-guo-shi-hao-shi-huai-zen-me-ban-ti-shi-ci-ban-ben-guan-li-yu-fu.html) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4、15.4
- **#1486 标签式提示词按“主题→风格→品质→构图”四块排，最不能丢的放最前；(词) 或 (词:1.3) 加权只在部分工具有效、1.0 为基准、宜小幅；一次别塞太多，想避开的东西挪到负面** — [ComfyStudio](https://comfystudio.io/blog/prompt-engineering-basics) · 教程/文章 · 许可标注:未标注
- **#1590 FLUX/Z-Image 与 SDXL 要分开写：前者写 2–4 句完整句子、明确写出“左侧/背景里/手里拿着”的空间关系、图中文字放引号、删掉 masterpiece 类词并正面描述想要的东西；后者用逗号短语、权重 1.1–1.4、负面词保持简短；固定种子每次只改一处，CFG 太高会烧色** — [KI-Heimlabor（ki-heimlabor.de）](https://ki-heimlabor.de/anleitungen/prompting-bilder/) · 实测 · 许可标注:未标注 · 次要子分类:18.1、18.2
- **#1646 先看模型用什么文本编码器再决定写标签还是写句子：SD1.x/2.x 只有 CLIP，77 token 之后直接被截掉，要把主体和风格写最前、用短名词短语；SDXL 双 CLIP 对全局审美词更敏感；SD3/Flux 有 T5，可写完整句子和“猫在狗左边”这类空间关系** — [Atlas 研究笔记（laoujin.github.io）](https://laoujin.github.io/Atlas/research/2026-06-09-diffusion-models-from-noise-to-image-and-into-midjourney-v6/text-conditioning-via-clip-and-beyond/) · 仓库 · 许可标注:未标注
- **#1662 提示词权重必须用半角括号和冒号：中文输入法打出的（猫：1。2）在 A1111/Forge/ComfyUI/compel 里全都被当成普通文字；只换全角冒号 (猫：1.2) 会悄悄退化成 ×1.1；InvokeAI/compel 不认 (word:1.2)，要用 word+ / word- 或 (word)1.2** — [RecaTools（recatools.com）](https://recatools.com/guides/prompt-weights-full-width-brackets-pinyin/) · 教程/文章 · 许可标注:未标注

### 15.3 标签与自然语言(6)

- **#61 Anima 指南：标签＋散文混合模式 (Hybrid)** — [Civitai 公开文章 (无明确许可，仅摘要+短标签)](https://civitai.com/articles/35368/the-ultimate-anima-prompting-guidebook-all-you-need) · 教程/文章 · 许可标注:无明确许可(仅摘要/链接) · 次要子分类:17.2
- **#492 Seedream 4.0/4.5 写法：主体+动作+环境的自然语言、写明用途、文字加双引号、编辑时说清不变部分** — [BytePlus ModelArk Seedream 4.0-4.5 prompt guide](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/seedream-4-0-5-0-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#527 参考图混合要点名“关系词”：double exposure of / composited into / with the texture of 结果完全不同** — [God of Skills Blending & Reference Images](https://godofskills.com/guides/ai-blending-reference-images) · 教程/文章 · 许可标注:未标注
- **#633 A1111 交替词 [a|b]：每一步轮换一次，得到两种概念的融合体（如半猫半狐、两种材质混合）；列表到尾自动循环，重复写某项可加大其比重** — [AUTOMATIC1111 stable-diffusion-webui Wiki（AGPL-3.0）](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features) · 教程/文章 · 许可标注:AGPL-3.0(仅记链接/要点) · 次要子分类:15.2、17.4
- **#642 点彩画（pointillism）：写“小而纯、不混合的色点 + 互补色并置靠视觉混色”，色点密度随景深变化（焦点细密、远处与暗部更开），并在负面排除半调网点和像素格** — [PromptAtlas / Director's Lookbook](https://promptatlas.co/prompts/pointillism-art-prompt) · 教程/文章 · 许可标注:未标注
- **#1324 Seedream 5.0 的强项与写法：吃自然语言长句和摄影器材语言；能“看一对前后对照图学会变化再套到第三张”；对数量、颜色、空间关系服从度更高，还能读懂图上画的箭头/框/色块标记** — [Replicate 博客（replicate.com）](https://replicate.com/blog/how-to-prompt-seedream-5) · 教程/文章 · 许可标注:未标注

### 15.4 诊断与实验方法(5)

- **#64 Anima 管线：抽象词拆成可见特征，不自造标签** — [GitHub Tomiigo/anima-prompt-pipeline (MIT)](https://github.com/Tomiigo/anima-prompt-pipeline) · 仓库 · 许可标注:MIT · 次要子分类:15.3
- **#264 提示词增删实验：哪些词可以删，哪些值得加** — [Kawaii Prompt Lab（Trim vs Boost Across 10 Themes）](https://kawaiipromptlab.com/en/tips/prompt-refinement/) · 实测 · 许可标注:未标注
- **#443 inpaint 接缝三原因分开处理：Mask blur、Inpaint area/padding、Masked content + denoise** — [AIとつくる仕事場 Stable Diffusion inpaintの継ぎ目を消すマスクぼかし設定](https://blog.kxkxks.com/sd-inpaint-mask-blur-seam-settings/) · 教程/文章 · 许可标注:未标注
- **#962 出全黑图的排查：多为 FP16 计算溢出成 NaN——同设置重跑确认 → 缩小提示与尺寸 → 只让 VAE 解码用 FP32 → 仍黑再全 FP32 对比 → 换模型/调度器；一次只改一项；全黑=数值问题，局部崩坏更可能是提示或模型相性；模型只加载一次可提速约 2 倍** — [りんかイラスト AIニュース (rinkaillust.com)](https://rinkaillust.com/prompt-library/news/ai-news-sd-black-image-fp16-nan/) · 实测 · 许可标注:未标注 · 次要子分类:17.3
- **#1542 迭代提示词一次只改一个子句：六槽（主体、动作、场景、机位、光、风格）基本互相独立，先说出“最糟的那一点”再只改对应槽；固定 seed，没有 seed 先把原提示跑两次看噪声底；同一失败换五六种说法都在就是输入问题，改用参考图、拆成生成＋局部修、或换模型** — [MarketDragon](https://marketdragon.ph/blog/iterating-on-a-prompt) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5、2.2

### 15.5 标签资源与分类参考(2)

- **#23 约 900 条构图/角度/姿势标签表（资源线索）** — [note.com 月ヶ瀬そら](https://note.com/sora_tsukigase/n/n9500741037fd) · 资源线索 · 许可标注:未标注 · 次要子分类:2.2
- **#90 TagSDanbooru：两级中文分类思路** — [GitHub s0upderef/TagSDanbooru (无 license，仅链接+要点)](https://github.com/s0upderef/TagSDanbooru) · 仓库 · 许可标注:无明确许可(仅摘要/链接)

### 15.9 其他/待细分(2)

- **#863 图中文字字体：Impact / Anton 风格——超粗压缩无衬线全大写、字距极紧、字腔极小、白字粗黑描边，用于梗图标题、小报头条、抗议牌和健身海报；别写成更轻透的 Trailer Condensed 或宽圆的 Creator Hook Black** — [Director's Lookbook](https://directorslookbook.app/look/impact/) · 教程/文章 · 许可标注:未标注
- **#1334 眼泪像“玻璃珠贴在脸上”时，试写“力”而不是写泪：附着在下眼睑、表面张力聚成滴、重力拉长下滑并留下连续湿痕；同种子 A/B 实测：高光核心多约 59%、湿区少约 20%，改变的是“光泽质感”而不是泪的形状** — [ArtArch Newsroom（artarch.ai）](https://www.artarch.ai/blog/ai-tear-fluid-physics-portrait-prompt) · 实测 · 许可标注:未标注

## 16 多角色与互动语法(38 条)


### 16.1 多角色提示词结构(10)

- **#65 Anima 管线：人数标签 + 成年锚点 + 位置绑定** — [GitHub Tomiigo/anima-prompt-pipeline (MIT)](https://github.com/Tomiigo/anima-prompt-pipeline) · 仓库 · 许可标注:MIT · 次要子分类:16.4、19.1
- **#194 多角色提示词结构：质量词，共用场景 BREAK 角色A BREAK 角色B** — [Tensor.Art 文章（Multi-character Prompting & Inpainting）](https://tensor.art/articles/824178785285887267) · 教程/文章 · 许可标注:未标注
- **#372 NovelAI V5 多角色：更多角色栏、画布上点位置、标签+日语句子混写** — [るんるんスケッチ NovelAI マルチキャラクタープロンプト解説](https://runrunsketch.net/nai-multichara-prompt/) · 教程/文章 · 许可标注:未标注 · 次要子分类:16.3、17.1
- **#394 多人画面：视线要分开写“谁看什么”，生成后按八项逐一检查** — [Qiita 2人以上のAI漫画生成が崩れる理由](https://qiita.com/Sato-310/items/406f3b08c8c3a849295b) · 教程/文章 · 许可标注:未标注
- **#1149 Anima 多角色不串色：人数与场景用标签，每个人用“一句话＝位置＋外貌＋服装＋动作”（The girl on the left has…），实测纯标签 5 张中只有 1 张对，逐人成句 5/5** — [KOBO Lab (localai-kobo.com)](https://localai-kobo.com/anima-multiple-characters/) · 实测 · 许可标注:未标注
- **#1176 双人同框不用 LoRA 的四段式写法：先锁人数→再定左右/前后→每人一整块写完发色瞳色服装→共享的背景光线风格放最后** — [PixAI Blog（blog.pixai.art）](https://blog.pixai.art/en/two-character-prompt-no-lora/) · 实测 · 许可标注:未标注 · 次要子分类:5.1、10.1
- **#1245 SDXL 多角色+多 LoRA：全局行先声明站位（A at right, B at left）和互动，再用 right: / left: 分块各写各的触发词与细节；两个角色 LoRA 都降到 0.6–0.7（起点 0.65），触发词只放在各自区块；负面加 feature mixing、swapped outfits；DiT 模型可直接用散文写互动** — [PixAI Blog（blog.pixai.art）](https://blog.pixai.art/en/multi-character-lora-generation-guide/) · 教程/文章 · 许可标注:未标注
- **#1260 Forge Couple（Attention Couple，SD1/SDXL/Anima）分区写多角色：Basic 模式“一行＝一块区域”（横向从左到右、纵向从上到下），每行都先写总人数（2girls…）再写该角色；首行或末行可设为全局背景；多人共用的服装/表情用 {key:内容} 定义一次、其他行写 {key} 复用；仓库 GPL-3.0** — [GitHub Haoming02/sd-forge-couple（GPL-3.0）](https://github.com/Haoming02/sd-forge-couple) · 仓库 · 许可标注:GPL-3.0(仅概述/不摘录) · 次要子分类:16.2
- **#1338 多人图的三种失败各有解：属性串色（红外套/蓝围巾互换）用“位置锚定＋每人一句”；人数漂移用“换说法重复人数＋给每人一个角色”，六人以上改写人群；脸随人数变糊就只让一张脸清晰；用视线和接触写关系，超过三个特定角色就分开生成再合成** — [Prompture Blog（prompture.app）](https://prompture.app/blog/prompting-groups-and-multiple-subjects) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.1
- **#1484 多角色“分块写法”：Image 1 is A / Image 2 is B → 每人一个固定特征块（发、年龄段、体型、标志、服装）→ Blocking 行写谁在左谁在右、朝向和视线、Two people only → 场景 → keep 行；两人至少三处可见特征不同，坏一张脸只编辑那一个人** — [IImagined.ai](https://iimagined.ai/blog/ai-consistent-multiple-characters) · 实测 · 许可标注:未标注 · 次要子分类:15.1、19.2

### 16.2 区域分配与重叠处理(24)

- **#192 Regional Prompter：按区域分配提示词（AGPL-3.0，仅记要点）** — [GitHub hako-mikan/sd-webui-regional-prompter（AGPL-3.0）](https://github.com/hako-mikan/sd-webui-regional-prompter/) · 仓库 · 许可标注:AGPL-3.0(仅记链接/要点) · 次要子分类:17.4
- **#193 Regional Prompter 进阶：共通提示词、Latent 模式与 ADetailer [SEP]** — [Civitai 文章（Using Regional Prompter Extension in Automatic1111）](https://civitai.com/articles/3437/using-regional-prompter-extension-in-automatic1111) · 教程/文章 · 许可标注:未标注 · 次要子分类:17.4
- **#195 角色重叠时：按身体部位而不是按角色重绘** — [Tantabus Gen Guide（Regional Prompting）](https://lunabooru.org/pages/genguide-advanced-regional) · 教程/文章 · 许可标注:未标注 · 次要子分类:16.4
- **#328 Forge Couple：换行分区、首行做公共背景、Horizontal 才是左右并排** — [なないろ note Forge Couple 使い方とプロンプト基本構文](https://note.com/nonb0716/n/n02ce7117ac22?hl=en) · 教程/文章 · 许可标注:未标注 · 次要子分类:10.1、18.1
- **#329 Regional Prompter 左右双人：颜色词只写在各自区段** — [Rinka Illust How to Use Regional Prompter](https://rinkaillust.com/prompt-library/guide/regional-prompter-guide/?lang=en) · 教程/文章 · 许可标注:未标注 · 次要子分类:16.1、18.1
- **#565 蓝晒（cyanotype）：只有普鲁士蓝和纸白两色、没有灰；蓝色区域要手刷不齐的边，外面留白纸** — [Visual Sandbox: Cyanotype](https://visualsandbox.com/techniques/print/print-processes/cyanotype/) · 教程/文章 · 许可标注:未标注
- **#720 湿壁画（buon fresco）：写“颜料吸进湿石灰灰泥里的哑光粉感”、土色有限色板、分区作业的接缝和克制的发丝裂纹；明确 no gloss，否则会变成油画或数码壁画** — [Director's Lookbook / PromptAtlas / SpicyAPI](https://directorslookbook.app/look/fresco-wall-painting/) · 教程/文章 · 许可标注:未标注
- **#742 青花瓷（qinghua / 钴蓝釉下彩）：只用一种蓝，从淡水色晕染到浓墨般的勾线分出层次，画在有光泽的白瓷胎上并带釉层积釉；分区带状边饰、缠枝莲、云纹、海水龙纹；别画成荷兰代尔夫特风俗画或平面蓝色矢量纹样** — [Director's Lookbook / ArtStyles / MDPI Electronics](https://directorslookbook.app/look/blue-and-white-porcelain/) · 教程/文章 · 许可标注:未标注
- **#906 多人图“串色”先分清三种：空间串（左边红衣染到右边人）用区域条件 ConditioningSetArea / Regional 解决；属性串（blue hair, yellow eyes 里蓝色跑到眼睛）区域法管不了，要靠 Cutoff 一类的属性绑定；脸不稳定则要 FaceID / LoRA——三种问题各用各的工具** — [Easton Dev Blog](https://eastondev.com/blog/en/posts/ai/20260828-comfyui-regional-prompting-multi-subject/) · 教程/文章 · 许可标注:未标注
- **#915 壁咚三要素：墙（against wall）+ 手（hand on wall / arm up）+ 距离（face to face、leaning forward）；单写 kabedon 常只是两人站在墙前。用 BREAK 分写“咚的一方/被咚的一方”，NovelAI 用 source#kabedon / target#kabedon，Regional Prompter 把手臂只放施动者区域** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/kabedon-prompt-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.2、16.3
- **#961 ComfyUI Conditioning Layers 区域提示：每条 conditioning 配一张可编辑灰度 Influence Field；FIXED = 分区各管各、BLENDED = 渐变过渡；字段可由重复/变形/模糊/渐隐/反相程序生成或手绘；灰度值是重叠处的“分摊比例”而非不透明度，不保证像素级边界，也不是 inpaint** — [りんかイラスト AIニュース (rinkaillust.com)](https://rinkaillust.com/prompt-library/news/ai-news-comfyui-regional-prompting-conditioning-layers/) · 教程/文章 · 许可标注:未标注
- **#1017 双人分区提示：MAIN 写共享场景/动作，PERSON 1/2 只写各自身份，节点内部拼成“共享+身份”两区** — [alphaziod/saya-comfy-couple-plus (GitHub, license 未标明)](https://github.com/alphaziod/saya-comfy-couple-plus) · 仓库 · 许可标注:未标注
- **#1044 双人分区的四档工具：BREAK 分块（不分区但防互相稀释）→ Regional Prompter 1行2列 → Forge Couple 矩形/蒙版 → ComfyUI Conditioning (Set Area)+Combine；两人身体重叠（拥抱、搭肩）时分区失效，改为按肢体逐块 inpaint 并在每块重写角色特征** — [BeastForge Gen Guide](https://beastforge.org/pages/genguide-advanced-regional) · 教程/文章 · 许可标注:未标注
- **#1057 两个角色 LoRA 同时全局加载必然串脸：靠空间隔离解决——区域提示/bbox 每个 LoRA 只管自己半边，或先出 A 再遮罩局部重绘 B，最后低去噪整体过一遍统一光照；先给每人独立身份再写互动** — [Reddit r/StableDiffusion](https://www.reddit.com/r/StableDiffusion/comments/1v1u7ap/any_solutions_for_using_two_character_loras_in/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、6.6
- **#1072 Attention Couple（区域注意力遮罩）两个参数：base_weight（默认 0.5）控制共享提示在各区域里的强度，调低让角色块更独立；mask_dilation（默认 22px）把遮罩外扩，防止飘发、披风、手持道具被裁出区域而不受任何提示控制** — [ComfyUI Cloud（comfy.icu）](https://comfy.icu/node/PromptChain_AttentionCouple) · 教程/文章 · 许可标注:未标注 · 次要子分类:13.1
- **#1080 双人同框（two shot）防串脸四步：先把两人写成明显不同的人（年龄/发型/服装拉开），给两人同一景别（both framed from the chest up），写明排列和视线，只用一个统一光源，两人之间留空隙不重叠** — [ZOOOP Glossary](https://zooop.ai/glossary/camera/two-shot) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.1、6.6
- **#1108 两人同框防“串脸”：身份要放进各自的空间通道——分开站用区域提示（底提示只写共享场景、左右两区各写一人并留小重叠、调低底提示权重），有拥抱/重叠就先出构图再分别蒙版重绘每张脸** — [Apatero](https://apatero.com/blog/multi-character-scenes-two-locked-identities) · 教程/文章 · 许可标注:未标注
- **#1121 双角色分区提示：先用 BREAK 把每个角色标签分块防“融合怪”，再用 Regional Prompter / Forge Couple / ComfyUI Set Area 左右分区，质量标签放共享段；角色有肢体接触时分区失效，改按身体部位蒙版重绘** — [Tantabus Gen Guide](https://tantabus.ai/pages/genguide-advanced-regional) · 实测 · 许可标注:未标注
- **#1136 Regional Prompter 的 Base 与 Common 区别：人数词放 Base（全图两人），放 Common 会被复制到每个区域（可能变四人）；双人细节多时把 base 权重从 0.2 提到 0.5 左右，先小提示把分区跑通再加细节** — [GymDreams8 Blog](https://gymdreams8.com/blog/regional-prompter/) · 实测 · 许可标注:未标注
- **#1212 ComfyUI 双角色互动的分阶段采样：前 20–35% 步数只用一条描述“互动+背景+视角”的整图提示，之后再加左右半区（带重叠）的单角色提示；切换越晚互动越稳但角色特征越弱，可提高角色提示强度补偿** — [ComfyUI Resources（wyrde.github.io）](https://wyrde.github.io/ComfyResources/nodes/Multiple%20Subject%20Workflows/) · 仓库 · 许可标注:未标注 · 次要子分类:6.6、17.3
- **#1228 双人同框的属性串味（attribute leakage）不是写得更用力能解决的：模型没有“这块是 A、那块是 B”的阶段；解决靠结构——分区提示/蒙版/分人参考槽，或先做好一人再蒙版加第二人；设计上让两人发长、配色、体格明显不同，并拉开前后景深度** — [Unlimited Studio Learn（unlimitedstudio.io）](https://www.unlimitedstudio.io/learn/multiple-characters-one-scene) · 教程/文章 · 许可标注:未标注
- **#1293 ComfyUI 分区写多主体：每人一个 CLIP 编码＋ConditioningSetArea 矩形（坐标为 8 的倍数），再加一个强度 0.3–0.5 的全画布背景条件放光线和氛围，最后 ConditioningCombine；防串色靠短提示＋差异化配色** — [OnePlaceForAI（oneplaceforai.com）](https://oneplaceforai.com/learn/lesson/regional-prompting-multi-subject) · 教程/文章 · 许可标注:未标注
- **#1468 双人图命中率实测（同 seed 同参数每档 9 张）：不写人数 0/9 出双人；加“2people(1girl and 1boy)”2/9 且特征互相污染；把每人的特征用 and 串进各自括号“(1girl and brown long hair and red shirt)”6/9 但颜色仍串；Regional Prompter 左右分区 9/9 且左右位置、发型服装固定** — [酷酷的个人博客（kukugui.com）](http://www.kukugui.com/blog/article-74.html) · 实测 · 许可标注:未标注 · 次要子分类:10.1、15.2
- **#1652 多个固定角色同框别一次出图硬叠多个 LoRA：先用基础模型按“N 个人＋各自外观＋同一场景”生成构图，再分割出每个人的区域，按描述匹配后逐个蒙版重绘、套各自 LoRA，并用姿势/深度 ControlNet 保住原动作** — [Amogh Vaishampayan 博客（amoghv.com）](https://amoghv.com/2024/12/25/generating-images-with-multiple-consistent-characters-using-ai/) · 教程/文章 · 许可标注:未标注 · 次要子分类:17.4

### 16.3 互动动作语法(3)

- **#134 NovelAI V4 多角色动作标签 source#/target#/mutual#** — [NovelAI Journal（V4 Full 公開）](https://journal.novelai.net/novelai-diffusion-v4-full%E7%89%88-%E6%AD%A3%E5%BC%8F%E5%85%AC%E9%96%8B%E3%81%97%E3%81%BE%E3%81%97%E3%81%9F-e1d9ba4057dd/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.6、17.1
- **#280 NovelAI 多角色互动语法 source# / target# / mutual#** — [NovelAI Documentation（Multiple Characters）](https://docs.novelai.net/en/image/multiplecharacters/) · 实测 · 许可标注:未标注 · 次要子分类:6.6、17.1
- **#1192 NovelAI V4/V5 多角色写法：人数标签只放基础提示、角色提示以 girl/boy/other 开头不带数字；按列表顺序从上到下、从左到右排位；source#/target#/mutual# 标明谁对谁做动作，串色用角色自己的负面框** — [MooshieUI Wiki（mooshieui.com）](https://mooshieui.com/wiki/novelai-prompting) · 教程/文章 · 许可标注:未标注 · 次要子分类:16.1

### 16.4 人数控制与防分身(1)

- **#165 solo 与 solo focus 的区别、防分身** — [スタジオ真榊 画像生成プロンプト大辞典（illustrious向け）](https://studiomasakaki.com/articles/10051055/) · 教程/文章 · 许可标注:未标注

## 17 模型特性与参数(69 条)


### 17.1 NovelAI 特性(5)

- **#368 职业服装词表（NovelAI V4.5）：职业名 + _uniform + 一两件标志物** — [NovelAI 5ch Wiki 服飾/制服](https://seesaawiki.jp/nai_ch/d/%c9%fe%be%fe/%c0%a9%c9%fe) · 教程/文章 · 许可标注:未标注 · 次要子分类:4.1
- **#369 NovelAI V5：日语可用，但英文标签更具体** — [ATS Project NovelAI プロンプトの作り方](https://app.ats-project.net/novelai-guide/prompt-basics/) · 教程/文章 · 许可标注:未标注
- **#370 NovelAI V5 与 V4.5 的差别：细节密度、自然语言与标签效力** — [TAGs NovelAI タグ見本帳 V4.5 / V5](https://tags.gallery/) · 教程/文章 · 许可标注:未标注
- **#371 从 V4.5 迁移到 NovelAI V5 的五步核对** — [イツキ AI Laboratory NovelAI V5 移行の5ステップ](https://note.com/itsuki_ailab/n/na3cc80de57a0?hl=en) · 实测 · 许可标注:未标注
- **#1565 NovelAI V4.5/V5 的语法不是 SD：权重写 1.3::tag :: 或 {{tag}}，(tag:1.3) 会当垃圾文本；质量开关已在末尾自动补 masterpiece 等，别手写重复；负权重 -1::hat :: 可移除物件、-1::monochrome :: 找回颜色；预设负面里已含 film grain 等时正面写它不生效** — [AniworldAI](https://aniworldai.org/engine/nai/agents.md) · 教程/文章 · 许可标注:未标注

### 17.2 Illustrious/NoobAI/Anima 特性(6)

- **#330 三大底模的质量串与参数对照：Illustrious / NoobAI / Pony** — [ModelTrends Illustrious, NoobAI and Pony prompting](https://modeltrends.ai/ai-model-guides/illustrious-pony-prompting-tags) · 教程/文章 · 许可标注:未标注
- **#334 WAI-Illustrious 九条规则实测：真正起作用的只有分级、成年、内容词** — [SirenRender Illustrious Prompt Guide: 9 Rules Tested](https://prompts.sirenrender.com/illustrious/prompt-guide/) · 实测 · 许可标注:未标注
- **#343 Illustrious 涙表现 10 种对照：sobbing 要配 open mouth 才和 crying 拉开差距** — [イラ裏レシピ 悲しみ・涙表現（Illustrious-XL）](https://iraura.net/situation/sad-guide/) · 实测 · 许可标注:未标注
- **#396 WAI-Illustrious 参数要点：CFG 5–7、用 LoRA 降到 3.5–5、负面加 3d 更平涂** — [note れん WAI-illustrious 基本メモ](https://note.com/ren_ai_coach/n/n2fb066b01801) · 教程/文章 · 许可标注:未标注 · 次要子分类:17.3
- **#494 HunyuanImage 3.0：主体与动作先写，再写画质风格、构图视角、光影氛围、技术参数；官方改写原则“客观、物理一致、由总到分”** — [Tencent-Hunyuan/HunyuanImage-3.0（Hunyuan Community License）](https://github.com/Tencent-Hunyuan/HunyuanImage-3.0/blob/main/Hunyuan-Image3.md) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4
- **#1358 Illustrious 习惯搬到 Anima 同种子实测：WAI/NoobAI 推荐质量词和定番负面词（5 词或 29 词）、CFG 7、下划线写法都会把画换成“另一张”，下划线变化最大；(word:1.4) 几乎无效（3.0 才见效、0.3 也不消失），BREAK 只是一个普通单词；可带走的只有标签词汇与书写顺序** — [あおくま（note.com）](https://note.com/ai_on_desk/n/n72f6f4e58dfe) · 实测 · 许可标注:未标注 · 次要子分类:18.1、18.2

### 17.3 采样参数与画幅(46)

- **#63 Crody 推荐参数：Euler A / CFG 3–5 / 20 步 / hires 0.4–0.5** — [note.com Crody 公开文章 (无明确许可，仅摘要)](https://note.com/crody/n/nd11513bd8b48) · 教程/文章 · 许可标注:无明确许可(仅摘要/链接)
- **#374 Z-Image：Turbo 不读负面，“不要糊”要写成正面的 crisp, sharp** — [Z-Image Prompt Builder (takato0725, GitHub Pages)](https://takato0725.github.io/Z-image-prompt-builder/) · 仓库 · 许可标注:未标注
- **#442 img2img / inpaint 的 denoise 档位：0.2–0.35 整理、0.4–0.55 修手脸、0.6–0.75 换衣服** — [Rinka img2img と inpaint の使い方](https://rinkaillust.com/prompt-library/guide/img2img-inpaint-guide/) · 实测 · 许可标注:未标注
- **#482 Qwen Image 2512 参数档：guidance 2–4 自由、5–7 平衡、8–10 严格（文字），终稿关加速** — [fal Qwen Image 2512 Text to Image Prompt Guide](https://fal.ai/learn/devs/qwen-image-2512-text-to-image-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#509 Z-Image Turbo 特性：不吃负面提示（guidance 0）、喜欢长而具体的描述、约 8–12 步，约束要写进正向提示** — [Tongyi-MAI/Z-Image-Turbo PROMPTING GUIDE（Hugging Face 讨论区）](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo/discussions/8) · 标签表/词频 · 许可标注:未标注
- **#517 像素画提示：写颜色数量加具体色相、写网格尺寸当细节预算、游戏等角写 isometric 2:1 而非 3/4 透视** — [PromptMake Pixel Art Prompts: Palette, Resolution, and Isometric Sprites](https://promptmake.net/blog/pixel-art-ai-prompts) · 教程/文章 · 许可标注:未标注
- **#538 HiDream-I1 参数：Full 版 CFG≈5、50 步、可用负面；Dev/Fast 是蒸馏版，CFG=1、负面留空、Dev 用 shift 6、28 步** — [Civitai: Hi-Dream Prompt-Engineering](https://civitai.com/articles/16050/hi-dream-prompt-engineering) · 教程/文章 · 许可标注:未标注 · 次要子分类:18.2
- **#650 蓝图（blueprint）风：深普鲁士蓝底 + 细白线，全图没有任何明暗和其他颜色；必须加尺寸线、点划中心线和右下角标题栏，再加折痕与不均匀的蓝，才不像加了蓝色滤镜的照片** — [Visual Sandbox](https://visualsandbox.com/techniques/styles/technical-drawing/blueprint/) · 教程/文章 · 许可标注:未标注
- **#653 Qwen-Image-Edit-2509（Apache 2.0）：支持 1–3 张图的多图编辑（人+人、人+商品、人+场景），原生吃姿势骨架、深度、边缘图；官方示例 40 步、true_cfg_scale 4.0、负面留一个空格** — [Qwen / Hugging Face](https://huggingface.co/Qwen/Qwen-Image-Edit-2509) · 标签表/词频 · 许可标注:未标注 · 次要子分类:17.4、18.2
- **#666 Hires.fix 起步值：放大 1.5×、重绘幅度 0.35、动漫放大模型、高清步数 10–20；超过 0.55 脸和构图会变，用 Latent 放大要把重绘提到 0.5–0.6** — [Rinka Illust Prompt Library](https://rinkaillust.com/prompt-library/guide/hires-fix-upscale/) · 实测 · 许可标注:未标注
- **#671 Wan 2.2 当图片模型用（帧数设 1）：两个模型的 shift 都设 1、尺寸守 SDXL 档（最长边不超过 1344）、采样器换 res_multistep/sgm_uniform、至少 20 步且大部分步数交给低噪模型** — [Stable Diffusion Art](https://stable-diffusion-art.com/wan-2-2-text-to-image/) · 教程/文章 · 许可标注:未标注
- **#672 Qwen-Image-2.1（Qwen Research License）：7B 视觉生成部分、生图与编辑一体、原生 RGBA 透明输出、最多 10 张参考图、可用圈注/涂画/蒙版指定局部编辑；默认 2048 档尺寸、40 步** — [Qwen / Hugging Face 模型卡](https://huggingface.co/Qwen/Qwen-Image-2.1) · 标签表/词频 · 许可标注:未标注
- **#678 体素（voxel）风：写“同一尺寸的立方体锁在三维网格上、曲线和斜线都变成整块台阶”，否则模型会交回一个方块大小不一的粗低多边形雕塑** — [Visual Sandbox](https://visualsandbox.com/techniques/styles/rendered-in-3d/voxel/) · 教程/文章 · 许可标注:未标注
- **#700 Lumina-Image-2.0（Alpha-VLLM，Apache-2.0）：2B 流式扩散 Transformer，提示前要拼“系统提示”模板；官方 Diffusers 参数 CFG 4.0、50 步、cfg_trunc_ratio 0.25、cfg_normalization=True** — [Hugging Face / Alpha-VLLM](https://huggingface.co/Alpha-VLLM/Lumina-Image-2.0) · 标签表/词频 · 许可标注:未标注 · 次要子分类:15.1
- **#713 SDXL-Lightning（ByteDance，CreativeML Open RAIL++-M）：1/2/4/8 步蒸馏版，步数必须和所选 checkpoint 一致、CFG 设 0、Euler + trailing 时间步；LoRA 版只在非 SDXL 原版底模上用** — [Hugging Face / ByteDance](https://huggingface.co/ByteDance/SDXL-Lightning) · 标签表/词频 · 许可标注:未标注
- **#723 FLUX.3 Image Klein（Black Forest Labs，2026-10，FLUX Kommunity License）：5.6B，蒸馏版 16 步无 CFG、Base 版 50 步；必须先用提示词扩写器写成完整场景描述，可在提示词后附 JSON 包围框控制布局** — [Hugging Face: black-forest-labs/flux-3-image-klein（FLUX Kommunity License）](https://huggingface.co/black-forest-labs/flux-3-image-klein) · 标签表/词频 · 许可标注:未标注 · 次要子分类:1.5
- **#724 Fibo 2.0 Dev（Bria，2026-10，CC BY-NC 4.0 非商用）：8B，生成与编辑合一，吃结构化 JSON 描述（VGL）；50 步、CFG 5.0、约 1 百万像素且边长为 16 的倍数；自带五种摄影风格，各用各自的负面提示** — [Hugging Face: briaai/Fibo-2.0-dev（CC BY-NC 4.0）](https://huggingface.co/briaai/Fibo-2.0-dev) · 标签表/词频 · 许可标注:未标注
- **#733 MOSS-Image-SFT（OpenMOSS，2026-10，Apache-2.0）：5B 从零预训练的 DiT，擅长中英长文本渲染与版式；默认 50 步、CFG 3、shift 5、负分支跳第 22 层、负面留空；提示词可用自然语言、标签串或 JSON 版式（yxyx 绝对居中坐标）** — [Hugging Face: OpenMOSS-Team/MOSS-Image-SFT（Apache-2.0）](https://huggingface.co/OpenMOSS-Team/MOSS-Image-SFT) · 标签表/词频 · 许可标注:未标注
- **#748 Chitra Tiny（Udgam Labs，2026-10-12，Apache-2.0）：212M 参数、从零训练、只出 256×256 的英文文生图小模型，笔记本约 3 秒一张；写整句场景描述而不是单词，擅长照片、绘画、风景、建筑、交通工具和食物，计数、多物体、位置、人脸和文字很弱** — [Udgam Labs](https://udgamlabs.com/models/chitra-tiny) · 实测 · 许可标注:未标注
- **#765 SANA-Sprint 1.6B（NVIDIA，Efficient-Large-Model/Sana_Sprint_1.6B_1024px_diffusers）：1–4 步出 1024px 的一步蒸馏模型，卡片标 Apache-2.0，但文本编码器 Gemma-2-2B-IT 另受 Gemma 使用条款约束，卡片写明“仅供研究”；默认 2 步、guidance 4.5，提示词写具体的视觉细节** — [Hugging Face / NVIDIA SANA](https://huggingface.co/Efficient-Large-Model/Sana_Sprint_1.6B_1024px_diffusers) · 标签表/词频 · 许可标注:未标注
- **#909 Z-Image Turbo 参数要反着 SDXL 的习惯：约 8–9 步、CFG 约 1（官方管线 guidance 0）、Euler + Simple；负面提示框在这个 CFG 下完全不起作用，所以把每个“不要”改写成正面里的“要”（blurry→sharp focus；bad hands→hands resting calmly on the table）** — [StableYogi / AIReiter / Tongyi-MAI](https://stableyogi.com/blog/z-image-turbo-prompts-and-settings) · 实测 · 许可标注:未标注
- **#925 ControlNet / img2img 起步参数：weight 0.8、starting step 0、ending step 1、pixel perfect on；SD1.5 用 control_v11 系（openpose / canny / lineart_anime / depth / softedge / tile / inpaint），SDXL 用 xinsir controlnet-union-sdxl-1.0；img2img denoising 0.45 + crop and resize，28 steps、CFG 7** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/controlnet-guide) · 教程/文章 · 许可标注:未标注
- **#1006 FLUX 3 画幅/分辨率与 LoRA 训练要点：15 种固定比例 21:9–9:21 或 auto（无参考图时 auto=1:1，非方图文生图要自己设）；比例和提示要一致——21:9 就给画面横向填充物（cliffs on one side, turquoise sea on the other）；分辨率 768sq 草稿 / 1k 默认 / 2k 印刷与需裁切 / 4k 最大（可能数分钟）/ match_input 仅编辑（≤4MP）；精确尺寸 width+height 每边 256–6256、≤16.8MP（带参考 4MP）、比例 ≤8:1；Klein LoRA：字幕只描述物体与位置、不写风格词，让触发词吸收画风，触发词用无意义短串（vqx、p3r5on）而不是含真实单词的（pdhalloween 会自己加南瓜）** — [Black Forest Labs Docs](https://docs.bfl.ml/guides/prompting_unified_technical) · 教程/文章 · 许可标注:未标注
- **#1013 SDXL 宽高比桶：只在训练桶内出图（1024×1024、1152×896/896×1152、1216×832/832×1216、1344×768/768×1344、1536×640/640×1536，均≈1MP），平台尺寸“先桶后放大裁切”；离桶分辨率是双头/重复身体的常见原因；Flux 每边约 768–1408 都较稳** — [aiofm.info](https://aiofm.info/en/guides/what-is-aspect-ratio-bucketing) · 教程/文章 · 许可标注:未标注
- **#1038 FLUX.2 [flex] 的参数面：guidance 1.5–10（默认 5）、steps 1–50（默认 50）、1–4 MP 与 9 种画幅、可选 prompt upsampling；没有负面提示框，固定 seed 可复现** — [CheaperGen（FLUX.2 [flex] Prompt Guide）](https://cheapergen.com/models/bfl/flux-2-flex/prompt-guide) · 教程/文章 · 许可标注:未标注
- **#1086 Z-Image Turbo 实测参数：8 步、CFG 1、euler 或 res_multistep＋simple/beta 调度；4 步皮肤发蜡，16 步出现胶片颗粒，25 步过度写实并开始多画物件；CFG>1 时间翻倍、3 以上烧图；分辨率越大细节越多但光变平、构图会移** — [Robert Gourley (robertcreative)](https://www.robertcreative.com/blog/z-image-turbo-best-settings) · 实测 · 许可标注:未标注
- **#1102 Z-Image Turbo 出图设置：8 步、CFG 1 不要动；分辨率两边都能被 32 整除且总像素不超过 1024×1024（例 32:9 用 1920×512）；LoRA 强度 0.65–0.75、多个 LoRA 合计 <1.0；没有负面提示，排除项写在正向提示末尾** — [Hack After Dark](https://www.hackafterdark.com/blog/z-image-turbo-generation-guide/) · 实测 · 许可标注:未标注
- **#1172 各架构官方推荐步数/CFG/采样器对照表：SDXL 28/5/Euler a、Anima 30/4/ER-SDE、Z-Image 28/4、Krea 2 Turbo 8/1、Qwen Image 2.1 40/1、FLUX.2 klein 4/1、FLUX.1 dev 20/3.5；切模型要连参数一起切** — [CoCo Studio Manual（studio.cocos-homes.com）](https://studio.cocos-homes.com/en/manual/generate/params/) · 实测 · 许可标注:未标注
- **#1199 FLUX.2 [klein] 9B 四个检查点别选错：蒸馏版固定 4 步、guidance 1.0（加步数几乎没用），Base 版约 50 步、guidance 4.0 且对 guidance 很敏感（LoRA 时试 3–5）；文本编码器 Qwen3 8B，先用 1024×1024，9B 为非商用许可、4B 为 Apache 2.0** — [Kenerate AI Blog（kenerateai.com）](https://kenerateai.com/blogs/flux-2-klein-9b-workflow) · 实测 · 许可标注:未标注 · 次要子分类:17.4
- **#1211 FLUX.2 [flex] 三个可调参数：guidance 1.5–10（默认 4.5，越高越贴提示但写实感下降）、steps 1–50（默认 30，越高细节越多越慢）、prompt_upsampling 默认开启——要逐字保留提示就关掉；草稿 steps 10，排版/高细节 guidance 7.5 + steps 50** — [Cloudflare Workers AI Docs（developers.cloudflare.com）](https://developers.cloudflare.com/ai/models/black-forest-labs/flux-2-flex/) · 教程/文章 · 许可标注:未标注
- **#1227 Z-Image Turbo 与 Z-Image 基础版参数别混用：Turbo 是蒸馏模型，8 步（官方代码写 9 inference steps）、CFG 1（即关闭引导）、不支持负面提示——CFG 1 时 ComfyUI 直接丢掉负面条件；基础版 28–50 步、guidance 3–5、支持负面；shift 越高越多步数花在早期定构图和脸** — [AI Empire（joinaiempire.com）](https://joinaiempire.com/guides/z-image-turbo-settings) · 实测 · 许可标注:未标注
- **#1241 Z-Image Turbo 官方参数：8 次 DiT 前向（Diffusers 里 num_inference_steps=9）、guidance 0、无负面提示词、FlowMatchEuler 调度 shift 3.0、1024² 默认、最长 512 token；不要加步数/CFG，排除项改写成正面描述，宽景靠画幅比例而不是写 wide shot** — [Windpaint（windpaint.ai）](https://windpaint.ai/blog/z-image-turbo-prompt-guide) · 实测 · 许可标注:未标注
- **#1277 FLUX.2 各变体的参数差异：turbo 固定 8 步、klein 8 步内且 CFG≤1、dev 可调步数和 CFG、flex 可调且专长文字、pro/max 不接受步数与 guidance；没有负面提示词，要写正向描述；参考图按“编号＋内容”分配角色** — [Fuser Articles（fuser.studio）](https://fuser.studio/articles/flux-2-prompt-guide) · 实测 · 许可标注:未标注
- **#1340 Gemini 图像模型（Nano Banana 系列）的 thinking_level 与分档：Nano Banana 2.1 可选 minimal/medium/high（默认 medium），3.1 Flash Image 与 Flash Lite Image 只有 minimal/high（默认 minimal）；Pro 思考不可关、会出最多两张不计费的中间构图图；思考 token 默认计费** — [Google AI Studio 文档（aistudio.google.com）](https://aistudio.google.com/docs/image-generation) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4
- **#1398 蒸馏（Turbo）模型到底丢了什么：同一提示 4 个种子实测——Z-Image Turbo 四张几乎同一构图（DMD 类蒸馏会坍缩到老师模型最常见的画面），FLUX 3 Image Klein（步数蒸馏）视角和光都在变，50 步不蒸馏的 HiDream-O1 反而最重复；低多样性来自训练方法而不是步数，Turbo 要换提示不要换种子，测多样性前先关掉提示扩写** — [Raydance（raydance.ai）](https://www.raydance.ai/blog/distillation-explained-few-step-models) · 实测 · 许可标注:未标注 · 次要子分类:2.2
- **#1414 FLUX.2 klein（4 步）对 Z-Image Turbo（8 步）112 张实测：Z-Image 强在“画什么”——拉丁文字 4/4 全对、手部干净、赛璐璐线条到位，但会把皮肤磨光、无视“左侧留空/竖排”这类布局指令；klein 强在“怎么画”——听从毛孔雀斑、限色水彩、构图留白，却文字 0/4、手指常坏；两者都做不到“正好 N 个”，CFG 1.0 下负面提示根本不计算** — [minimalcorp tech blog](https://tech.minimalcorp.com/en/posts/flux2-klein-vs-z-image-turbo) · 实测 · 许可标注:未标注 · 次要子分类:2.4
- **#1429 四个开放模型同提示对照（ComfyUI，2026）：Z-Image Turbo（6B，9 步，CFG 1）出精修广告感、Krea 2 Turbo（8 步，CFG 1）最像真实拍摄且细节跟随最好、Flux 2 Klein（4 步）最快且最听布光方向但东亚脸不稳、Qwen-Image 2.1（25 步，CFG 2）文字与多图编辑强；蒸馏模型 CFG 1 时负面提示失效，只能改正向措辞；许可各不相同** — [CRITICA](https://www.criticatv.com/z-image-vs-flux-klein-vs-qwen-image-krea-2-comfyui/) · 实测 · 许可标注:未标注
- **#1461 Z-Image 分 turbo 与 base 两档：turbo 是蒸馏版，CFG 固定 1、步数 8–12（默认 9），CFG=1 时负面提示词实际上不起作用；需要更强的提示词服从、更干净的细节或依赖负面词时换 base（CFG 3–5、默认 4，步数 20–30），而不是去拉高 turbo 的 CFG 和步数** — [Civitai Developer Docs（developer.civitai.com）](https://developer.civitai.com/orchestration/recipes/zimage) · 教程/文章 · 许可标注:未标注 · 次要子分类:18.2
- **#1476 成人角色“头大腿短、比例显得稚气”时：头身数（8 heads tall）＋small head＋long legs 放提示词最前面，腿被拉得怪就补 proportional body；画布改竖图（512×768、512×1024）比改词更有效，低分辨率时模型会把脸画大，配 Hires.fix；负面 big head, bad proportions, short legs 形成“正反夹击”；微调用比例滑条 LoRA** — [Generative AI Hacks（generative-ai-hacks.com）](https://www.generative-ai-hacks.com/stable-diffusion-body-proportions-tall/) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.7、18.2
- **#1477 各模型的步数/引导默认值别混用：Flux 2 Dev、Qwen Image/Edit、Z-Image 默认 28 步（20–35 最佳），蒸馏的 Flux 2 Klein 9B/4B 只要 4–8 步、引导 1–2，噪点多时该降引导而不是加步数；引导 Flux/Qwen 默认 4（3–5）、Z-Image 默认 5（4–7），超过 6 易过锐发平；负面提示只有 Z-Image 生效；LoRA 0.6–0.9，叠两个各 0.6** — [Scenario Knowledge Base（help.scenario.com）](https://help.scenario.com/articles/2667920033-optimize-generation-settings) · 教程/文章 · 许可标注:未标注 · 次要子分类:17.4、18.2
- **#1509 腾讯混元 Hy-Image API 两代差异（2026-10 文档）：Hy-Image-3.0 单轮文生图，提示词上限 8192 字符、宽高 512–2048 且面积不超过 1024×1024、37 个预设尺寸、最多 3 张参考图、自动改写提示（约 11 秒，官方建议保持开启）；Hy-Image-3.5-Preview 走 Chat/Messages 协议，10 万 token、最高 4K、多轮编辑与外部检索** — [Tencent Cloud（Hy Image API 文档）](https://www.tencentcloud.com/document/product/1300/83708) · 教程/文章 · 许可标注:未标注
- **#1532 年龄会漂是因为“年龄”是一捆线索（皮肤质地、面部体积、发际线、姿态、造型、光线）：写一行贴着主体的年龄锚点＋看得见的成熟线索（细纹、法令纹、眼下细褶、毛孔），造型保持中性，再配一行对应的负面；分辨率太低、步数太少都会把人“洗年轻”** — [SaacGames](https://saacgames.com/controlling-character-age-in-stable-diffusion.html) · 实测 · 许可标注:未标注 · 次要子分类:19.1
- **#1533 Qwen-Image 2.1（Qwen Research License，仅研究评测）实测：官方模板 CFG 1/25 步，作者定在 CFG 3＋负面＋APG/FreSca、euler/simple、1MP 25 步、2.5–4MP 20 步；CFG 1 会忽略负面、质感变平；换尺寸或步数差距大都会换图，先定尺寸再找种子；Turbo 8 步快 4–7 倍但会把非写实媒介拉向照片** — [stablediffusion.fr](https://stablediffusion.fr/guide/qwen-image-2-1) · 实测 · 许可标注:未标注
- **#1581 HiDream-I1 的写法：四个文本编码器（CLIP-L、CLIP-G、T5-XXL、Llama 3.1 8B）同读一段话，计数、颜色、物体关系强而精确位置弱；写 1–4 句 30–90 词、媒介和主体放最前（T5 只读约前 128 token）；Full 版真 CFG 5、50 步负面有效，Dev（28 步）/Fast（16 步）CFG 1 负面不起作用** — [SimpliGen（simpligen.io）](https://www.simpligen.io/prompting-guides/hidream-i1) · 实测 · 许可标注:未标注 · 次要子分类:15.1、18.2
- **#1597 FLUX.2 [flex] API 参数：guidance 1.5–10（默认 5，越高越贴提示词但写实感下降）、steps 1–50（默认 50，越高越细致）、prompt_upsampling 默认开启（会改写你的提示词）、最多 8 张参考图、宽高最小 64、seed 可复现；官方定位是文字排版与小细节保留，一般用途建议先用 [pro]** — [Black Forest Labs Docs（docs.bfl.ai）](https://docs.bfl.ai/api-reference/models/generate-or-edit-an-image-with-flux2-%5Bflex%5D) · 教程/文章 · 许可标注:未标注
- **#1629 Qwen-Image 系参数：true_cfg_scale 推荐 4.0（1–3 更自由、5–10 更听话但不自然），文生图 50 步、编辑 40 步、低于 20 步质量差；Edit-2509/2511 另有 guidance_scale=1.0；负面不用时填单个空格 " "；只用官方 7 档分辨率（1:1=1328²、16:9=1664×928 等，约 1.5–1.8MP）** — [DeepWiki（deepwiki.com，QwenLM/Qwen-Image 文档）](https://deepwiki.com/QwenLM/Qwen-Image/2.3-configuration-and-parameters) · 实测 · 许可标注:未标注

### 17.4 LoRA 与扩展(10)

- **#476 像素画：只写 pixel art 在很多模型里不生效，靠像素 LoRA 或 Pixelization 后处理** — [レベルマ Stable Diffusionでドット絵を生成する方法（note）](https://note.com/levelma/n/ne4c9067d11be) · 教程/文章 · 许可标注:未标注
- **#628 FLUX Holga 风格 LoRA（CtrlAltArt，HF 标 MIT）：触发词 “act1vate, Shot with a Holga camera,”，强度 0.8–1（最高 1.2，越高暗角越重），用 1:1 出图最像** — [Hugging Face CtrlAltArt（MIT）/ PromptHero](https://huggingface.co/CtrlAltArt/Flux_Holga_Photography_Style) · 标签表/词频 · 许可标注:MIT
- **#665 ControlNet 叠加配方：结构控制（姿势/深度）权重 0.85–1、结束 0.6–0.8；精修控制（canny/lineart/tile）0.5–0.7、结束 0.5–0.7；“结束百分比”是最被忽视、最能去掉描摹塑料感的参数** — [aiofm.info / CloudDock / r/StableDiffusion](https://aiofm.info/en/guides/comfyui-controlnet-stack-recipes) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1、15.2
- **#688 衍纸（paper quilling）风格 LoRA（CtrlAltArt，Hugging Face）：触发词 “Paper quilling, layered paper” 放句首，强度 0.8–1.2（ComfyUI 下 1 最好）；附带 Kontext 版，触发句 “make in a paperquilled style”** — [Hugging Face / CtrlAltArt](https://huggingface.co/CtrlAltArt/Paper_Quilling_and_Layering_style_Loras) · 标签表/词频 · 许可标注:未标注
- **#755 FLUX 德国表现主义电影 LoRA（CtrlAltArt/Flux_German_Film_Expressionism_Style）：卡片标 MIT，但底模是 FLUX.1-dev（非商用许可）；训练时用了触发词 act1vate! 放句首，强度建议 0.9–1 或更高，偏低会像草图** — [Hugging Face / CtrlAltArt (MIT, base FLUX.1-dev)](https://huggingface.co/CtrlAltArt/Flux_German_Film_Expressionism_Style) · 标签表/词频 · 许可标注:MIT
- **#934 原创角色一致性四类方法与起步强度（aiofm）：参考图适配器（IP-Adapter FaceID / InstantID / PuLID）> 训练 LoRA > 事后换脸 > 文字锚点；先锁脸再管身体；PuLID weight 0.8, start 0.0, end 0.8；InstantID adapter 0.8 + ControlNet 0.5；FaceID 0.85（身份）/ 0.4（风格）；face LoRA 0.8；视频模型先出关键帧再图生视频** — [aiofm.info](https://aiofm.info/en/guides/consistent-ai-character) · 教程/文章 · 许可标注:未标注
- **#937 手部修复四步栈（aiofm）：①预防：正面写明手在做什么（hands at her sides / holding a coffee mug），避开 showing palms；SDXL 负面 six fingers, four fingers, fused fingers…，Flux 负面无效改用正面 anatomically correct hands, five fingers visible ②手部 LoRA ≤0.6（Flux-Hands 0.4）③SDXL 用 MeshGraphormer 深度 + hand ControlNet 0.4–0.6 ④ADetailer hand_yolov8n：confidence 0.3、mask blur 6、denoise 0.5、padding 32、单独手部提示** — [aiofm.info](https://aiofm.info/en/guides/ai-hands-fix) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5、18.2
- **#1130 Qwen 2512（Krea 托管版）模型特性：写实优先、不加艺术化“滤镜”；人像肤质与脸部结构、风景细纹理、图中文字是强项；能理解空间关系和主体互动；不支持 LoRA，想要强风格或编辑感时换模型** — [Krea Docs](https://www.krea.ai/docs/user-guide/features/qwen2512) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.1
- **#1261 同一提示词＋同一种子在 SD WebUI（A1111/Forge）和 ComfyUI 出不了同一张图：①噪声生成位置不同（ComfyUI 在 CPU、WebUI 默认在 GPU）；②权重算法不同——WebUI 会把所有权重一起归一化（加一个词等于压低其他词），ComfyUI 原样使用 (word:1.2) 不归一化，所以同样数值在 ComfyUI 里通常更猛** — [Comfy with ComfyUI（comfyui.nomadoor.net）](https://comfyui.nomadoor.net/en/notes/sdwebui-comfyui-reproducibility/) · 实测 · 许可标注:未标注 · 次要子分类:15.2
- **#1278 系列图保持一致性分三级选工具：风格一致用风格参考（--sref / IP-Adapter）＋锁死模板只换 [SUBJECT]；短系列角色用 --cref（--cw 100 严格、0 只保留衣服气质）；长项目用 IP-Adapter FaceID 或训练 LoRA（15–30 张、权重 0.6–0.85，漂移再提到 0.9–1.0）** — [FreeAcademy · The AI Image Generation Handbook（freeacademy.ai）](https://freeacademy.ai/books/ai-image-generation-handbook/character-and-brand-consistency) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.1、15.2

### 17.9 其他/待细分(2)

- **#461 FLUX Kontext 编辑：简单直接、明说什么不变、一次只改一处（BFL 官方 skills，MIT）** — [black-forest-labs/skills flux1-models.md（MIT）](https://github.com/black-forest-labs/skills/blob/master/skills/flux-image-best-practices/rules/flux1-models.md) · 教程/文章 · 许可标注:MIT
- **#577 Recraft 官方实务技巧：理解差就换通用风格或降低 Artistic level；Logo 文字太僵就开“避免文字”；内容贴边用 Frame+外扩；脸手用 Creative Upscale；矢量用 recraftv3_vector** — [Recraft Docs: Prompting and image generation / Vector art](https://www.recraft.ai/docs/best-practices/prompting-and-image-generation) · 教程/文章 · 许可标注:未标注

## 18 质量与负面词(69 条)


### 18.1 质量头与画质词(18)

- **#331 NoobAI 质量档位=人气百分位，年代标签决定画风年代** — [Local AI Master Illustrious vs NoobAI](https://localaimaster.com/blog/best-local-anime-image-model) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.1、17.2
- **#575 FLUX.1 Krea Dev：写“真实的一刻＋光从哪来＋相机胶片”，别写 masterpiece/8k；guidance 4、28–32 步、1–1.5MP，无负面提示** — [ModelTrends.ai: FLUX.1 Krea Dev guide](https://modeltrends.ai/ai-model-guides/flux-krea-dev-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.3、17.3
- **#908 NoobAI-XL 的质量词与美学词是两套：质量词按人气百分位（masterpiece >95%、best quality 85–95%、good 60–85%、normal 30–60%、worst ≤30%），美学词只有 very awa（打分模型前 5%）和 worst aesthetic（后 5%）；负面词按用途分组挑，不要整墙照抄** — [BetterWaifu / Laxhar NoobAI-XL model card](https://betterwaifu.com/blog/noobai-guide) · 教程/文章 · 许可标注:未标注
- **#926 各模型的品质标签：SD1.5/SDXL masterpiece, best quality, highres；Illustrious/NoobAI 卡片官方档 worst / bad / average / good / best quality + masterpiece，放末尾；Pony score_9, score_8_up, score_7_up, source_anime, rating_safe 放开头；NovelAI 品质档 best / amazing / great / normal / bad / worst quality 与美学档 masterpiece(V4.5+) / top aesthetic(V4+) / very aesthetic / displeasing 分开** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/quality-tags-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#1043 Illustrious 质量词取舍：正向质量词可以不写（训练数据陈旧、占 token），负向只放 worst quality, bad quality 这类；sketch、simple background 放进负面会顺带封掉草图风和纯色背景；新的 Illustrious 1.0/1.1/2.0 过拟合模型反而需要较重的质量词收窄范围** — [bex's Stable Diffusion And Illustrious Guide](https://bextoper.github.io/bex-s-Stable-Diffusion-and-Illustrious-Guide/advanced/) · 实测 · 许可标注:未标注
- **#1050 NoobAI-XL v-pred 出图规则：Euler + v_prediction + zsnr、CFG 4–5 不超 5、总面积约 1024²；前缀 masterpiece, best quality, newest, absurdres, highres + 评级词；负面必须带反兽人块 mammal, anthro, furry, ambiguous form, feral, semi-anthro（e621 训练数据会渗出）** — [SkillsMP（weikinhuang/dotfiles：noobai-vpred-prompting）](https://skillsmp.com/creators/weikinhuang/dotfiles/config-pi-skills-noobai-vpred-prompting) · 教程/文章 · 许可标注:未标注 · 次要子分类:17.3
- **#1065 Anima 负面词别照搬 Illustrious 长清单：官方最小负面只有 worst quality, low quality, score_1~3, artist name；按“质量/文字/手/构图/安全”分组再按需加，手和肢体问题要在正面写清手怎么出现（both hands visible 或 hands out of frame）** — [lilting channel](https://lilting.ch/en/articles/anima-negative-prompt-shorten-illustrious) · 教程/文章 · 许可标注:未标注 · 次要子分类:18.2
- **#1067 质量串必须和模型家族匹配：Illustrious 用 masterpiece, best quality, very aesthetic, absurdres（负面 displeasing），NoobAI 加 newest/highres（负面 old, early），Pony 才用 score_9 系列；混用或 Pony LoRA 挂在 Illustrious 底模上是画面发灰发平的头号原因** — [LoRA Dataset](https://loradataset.com/blog/illustrious-xl-tags-list-quality-character-tags) · 教程/文章 · 许可标注:未标注
- **#1081 Illustrious 系质量词与负面词按模型给：基础版只需 masterpiece, best quality；WAI 系负面可短到 bad quality, worst quality, worst detail, sketch；要压写实感时负面加 photorealistic, realistic, 3d；absurdres 只是“大图细节”标签，不改变出图尺寸** — [MonAI Wiki](https://wiki.monai.art/en/tutorials/illustrious-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#1173 Anima 负面词应从官方短版起步：worst quality, low quality, score_1/2/3, artist name；把 Illustrious 的长负面按“质量/文字/手/构图/安全”五类拆开，按实际崩坏再加** — [lilting channel（lilting.ch）](https://lilting.ch/en/articles/anima-negative-prompt-shorten-illustrious) · 教程/文章 · 许可标注:未标注 · 次要子分类:18.2
- **#1237 NovelAI V4.5 质量词与负面词分三组：画质杀手（worst quality、jpeg artifacts、dithering、halftone、chromatic aberration）、多余元素（text、logo、watermark、signature、blank page）、解剖与构图错误（bad anatomy、bad hands、extra digits、mob face、bad perspective、multiple views）；用负权重语法 -1::flat color:: 压低不想要的风格** — [AI Art Basics Guide 1.1（hothottuk.neocities.org）](https://hothottuk.neocities.org/en) · 实测 · 许可标注:未标注 · 次要子分类:18.2
- **#1253 写实人脸的“反塑料”约束：提示词按 主体＋自然瑕疵＋皮肤表现＋眼/发＋光＋镜头语言＋构图＋反塑料约束 排列；强词 natural untreated skin、micro facial asymmetry、light-consistent catchlights、restrained contrast，避开 flawless、ultra beautiful、8K、HDR、symmetrical face、glowing skin** — [DADA AI Lab（dadacreative.co）](https://dadacreative.co/en/ailab/playbook/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3
- **#1300 Illustrious（SDXL 动漫底模）的质量词与负面词惯例：质量词放最前（masterpiece, best quality, amazing quality, very aesthetic, absurdres）当“画质旋钮”，负面核心只放八个（worst quality, low quality, bad anatomy, bad hands, extra digits, jpeg artifacts, signature, watermark）再按图补少量；用 BREAK 把质量/角色/服装/姿势分块，权重只给一两个关键元素** — [Wikiprompt Blog（wikiprompt.org）](https://www.wikiprompt.org/blog/best-illustrious-prompts) · 教程/文章 · 许可标注:未标注
- **#1331 放大（upscale）也是质量关：img2img 放大的重绘幅度按 0.1–0.2 近无损、0.2–0.35 最常用、0.35–0.5 加皮肤布料细节、0.5 以上会改构图；分块放大重叠至少 64px、重绘不超 0.35；四种放大伪影（光晕、接缝、塑料化、细节幻觉）各有对应修法** — [murage.ai 技能库 / Ferrox Labs（Apache-2.0）](https://murage.ai/skills/ai-image-upscaling/SKILL.md) · 教程/文章 · 许可标注:未标注 · 次要子分类:18.2
- **#1350 FLUX.2 [klein] 选型与写法：4B/9B 是“质量旋钮”、蒸馏版与 Base 版才是更关键的选择；蒸馏版 4 步、guidance 1.0，Base 版约 50 步、guidance 4.0；没有提示词扩写要自己写细节，hex 色要绑物件，不写 masterpiece/8k；编辑时说清改什么、留什么、每张参考图的角色** — [each::labs Blog（eachlabs.ai）](https://www.eachlabs.ai/blog/flux-2-klein-4b-vs-9b) · 实测 · 许可标注:未标注
- **#1354 Illustrious-XL 双人构图崩坏的 7 个原因：两人属性写在同一串里、没定“谁做谁受”、没定位置、一次塞太多接触、写了镜头看不到的部位、用质量词修结构问题、不记录失败；按“人数→识别→位置→主体→接触→镜头→表情→背景质量”8 步设计** — [masayuki kusumoto（note.com）](https://note.com/clever_daisy394/n/n94d61988dbbe) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.1、16.1
- **#1445 Anima 实测规则（266 张同种子单变量）：开头 masterpiece, best quality, score_7, safe，score_7 是画风旋钮不是品质开关；画师写成 @name 只写一位（不加 @ 时 0/4 出画风，五位时第一位也 0/4）；标签小写且逗号后空一格（无空格时雀斑/发色 0/4）；“谁在哪、光从哪来”用句子（标签 0/4、句子 4/4）；权重如 (chibi:2) 用明确级距；负面用模型卡短清单；中位长度约 56 词** — [KusArt 部落格（kusart.com）](https://kusart.com/zh-TW/blog/anima) · 实测 · 许可标注:未标注
- **#1491 NovelAI 负面（Undesired Content）是“破坏性”的：从默认 Light/Heavy/Human Focus 预设起步、越短越好，按单张需要再补；质量词只需一个质量＋一个审美、宁可压低坏的也别过度加“好”的；被禁掉的词会连带它依赖的元素一起消失** — [NovelAI Unofficial Knowledge Base](https://tapwavezodiac.github.io/novelaiUKB/Image-Generation.html) · 教程/文章 · 许可标注:未标注 · 次要子分类:18.2

### 18.2 负面词(49)

- **#74 n714 负面提示词：解剖/肢体/质量分组** — [GitHub n714/stable-diffusion-prompt-library-zh_CN (MIT)](https://github.com/n714/stable-diffusion-prompt-library-zh_CN) · 仓库 · 许可标注:MIT
- **#332 NoobAI 负面要排除兽人类：mammal / anthro / furry** — [Local AI Master Illustrious vs NoobAI（负面词）](https://localaimaster.com/blog/best-local-anime-image-model) · 教程/文章 · 许可标注:未标注
- **#333 负面词要短：从空开始，只加看到的 2–3 个问题** — [AI Gallery Stable Diffusion Negative Prompts](https://aigallery.app/guides/negative-prompts-guide/) · 教程/文章 · 许可标注:未标注
- **#373 负面提示词的原理：CFG=1 的蒸馏模型完全无效** — [Kawaii Prompt Lab ネガティブプロンプト解説](https://kawaiipromptlab.com/tips/negative-prompt-guide/) · 教程/文章 · 许可标注:未标注
- **#390 负面提示词不是固定文：先检查有没有否定掉正面要的东西** — [SeaArt Illustrious Danbooruタグプロンプト設計論](https://www.seaart.ai/ja/articleDetail/d97hdste878c739epi30) · 实测 · 许可标注:未标注
- **#391 负面词的“反向用法”：用负面把画面推向想要的方向** — [スタジオ真榊 プロンプト大辞典（ネガティブプロンプト）](https://studiomasakaki.com/articles/10051055/) · 实测 · 许可标注:未标注
- **#402 angel wings 会带出光环：负面写 halo 也常消不掉，改用 white feathered wings** — [iPentec 天使の羽を表現するプロンプト](https://www.ipentec.com/document/ai-image/image-generation-prompt-angel-wings) · 实测 · 许可标注:未标注
- **#426 持武器的负面词：手指组 + weapon detached from hand / incorrect grip / floating object** — [EdgeHUB Stable Diffusionで武器を構えるポーズの作り方（ネガティブ）](https://highreso.jp/edgehub/stablediffusion/weapon.html) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.5、13.2
- **#464 FLUX 不支持负面提示：把“不要什么”改写成“那里应该是什么”（BFL 官方替换表）** — [black-forest-labs/skills negative-prompt-alternatives.md（MIT）](https://github.com/black-forest-labs/skills/blob/master/skills/flux-image-best-practices/rules/negative-prompt-alternatives.md) · 教程/文章 · 许可标注:MIT
- **#536 恐怖图的负面与参数：负面写情绪和媒介（cheerful, cute, illustration），10–15 个词就够；CFG 4–7、别开 refiner** — [PromptZone: How to Prompt Dark, Atmospheric Horror Scenes in SDXL](https://www.promptzone.com/farrah_saleh/how-to-prompt-dark-atmospheric-horror-scenes-in-sdxl-8j4) · 教程/文章 · 许可标注:未标注 · 次要子分类:7.1、17.3
- **#602 锡版风的负面与分版：要和纸基照片、棕褐快照、银版（daguerreotype）的镜面、过度做旧区分开；先出干净版再出带工艺痕版** — [PromptAtlas](https://promptatlas.co/prompts/tintype-photography-prompt) · 教程/文章 · 许可标注:未标注
- **#617 SD 3.5 去掉物体靠“正向写清物体摆放”而不是负面提示；guidance 参考值 Large 2.5、NF4 量化版 7.5、Medium 5** — [Stability-AI/stability-ai-toolkit (GitHub)](https://github.com/Stability-AI/stability-ai-toolkit/) · 仓库 · 许可标注:未标注
- **#626 Chroma1-HD（lodestones，Apache 2.0）：基于 FLUX.1-schnell 的 8.9B 开源底模；写成一段“照片说明式”自然语言，负面提示真正生效，官方示例 40 步、guidance 3.0** — [Hugging Face lodestones/Chroma1-HD（Apache-2.0）/ Mage.space](https://huggingface.co/lodestones/Chroma1-HD) · 标签表/词频 · 许可标注:未标注 · 次要子分类:15.1、15.3
- **#649 印象派的“不要”：不是后印象派的旋涡笔触，也不是厚厚的刮刀堆料；笔触要小、轻、快，避开硬轮廓、黑色重阴影与平光** — [Director's Lookbook / NanoPrompts](https://directorslookbook.app/look/impressionism/) · 教程/文章 · 许可标注:未标注 · 次要子分类:5.7
- **#652 极简画面的负面词要比平时长一些（但别超过约 20 个）：no clutter, no props, no background objects, no texture, no grain, no vignette, no lens flare……逐个测试是否真有压制效果** — [Floniks](https://floniks.com/learn/prompting/minimalism-and-negative-space-prompts) · 实测 · 许可标注:未标注
- **#879 动漫负面词别贴 80 个标签的长墙：先用短的基础组，再按问题只加一组（手指 / 多肢体 / 低质 / 文字水印 / 裁切 / 全年龄 / 错误主体）；负面里的 cropped 会和 close-up 打架、blurry 会和想要的背景虚化打架；DiT 与 Tsubaki.3 这类读整句的模型应主要靠正面描述** — [PixAI Blog](https://blog.pixai.art/en/best-negative-prompts-anime-ai-art/) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.1
- **#920 真实皮肤词：subtle skin imperfections, fine peach fuzz, visible pores, mole；质感三选一 matte skin / dewy skin / oily skin；肤色 fair / pale / tan / dark skin；负面 overly smooth skin, doll-like** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/skin-texture-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#971 负面词是手术刀不是保险箱：①针对性——同一毛病出现两次以上才收进负面 ②优先级——常驻不超 8 个、总量不超正面词三分之一（25 词比 7 词多毁 11/30 张构图）③动态调整——每批按废图原因增删、两周复查无用即删；常驻 7 个：lowres, jpeg artifacts, worst quality / bad hands, extra fingers / watermark, text；负面写 full body 会把半身图推成远景** — [FlowPix AI 提示词工程](https://www.flowpixai.com/prompt-engineering/aihhcm2.html) · 实测 · 许可标注:未标注
- **#1018 负面词到底有没有用：CFG=1 的 Turbo/Lightning/LCM/schnell 完全无效，Flux dev 基本无效；固定种子做“留一法”消融** — [Samer Al-Qaisi](https://sameralqaisi.me/image-generation/foundations/negative-prompts-what-they-actually-do/) · 实测 · 许可标注:未标注
- **#1032 动漫负面词按模型的标签体系写，权重别超 1.5：(bad hands:1.8) 会让模型干脆把手藏到背后或裁出画面；Illustrious/NoobAI 额外加 old, oldest 推向新画风** — [WaifuStack](https://waifustack.com/posts/negative-prompts-for-anime-ai-images/) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.2、17.2
- **#1060 负面词“出什么错加什么”：从质量/人体崩坏/文字水印三块基础套组起步，Illustrious/NoobAI 把最想避免的放最前；单人图用正向 solo + 负向 multiple girls, 2girls 两面夹；负向写太多会收窄正向表现（负向 muscular 会让健康体型变太瘦）** — [RinkAIllust Prompt Library](https://rinkaillust.com/prompt-library/guide/negative-prompt/?lang=en) · 教程/文章 · 许可标注:未标注
- **#1094 排除项按模型“方言”写：Midjourney 用末尾 --no（少于 5 项）、FLUX/Flux 2 把“不要什么”改写成正面替代场景、SDXL 负面框只加 1–5 个实测问题词（顽固再用 (problem:1.2)）、GPT Image 写一句明确指令、Ideogram 把要出现的字用引号锁住；先跑 4 张不加排除的样图记下真实失败再补** — [PromptMake](https://promptmake.net/blog/negative-prompt-guide-2026) · 实测 · 许可标注:未标注
- **#1109 固定种子实测负面词（PixAI Tsubaki.3）：往负面框加 "text, letters, writing" 只会改字母形状、招牌上仍有乱码；在正向里描述想要的结果（blank sign、plain softly lit backdrop）更可靠，剩下的问题用单点编辑修** — [Hashnode (abiramivina)](https://abiramivina.hashnode.dev/testing-the-best-negative-prompts-for-anime-ai-art-with-fixed-seeds) · 实测 · 许可标注:未标注
- **#1124 负面提示的工作原理与用法：它是“被推离的第二个提示”，先空负面出四张找反复出现的瑕疵再用 2–4 词点名；长列表让画面变平庸，Flux/Qwen/Z-Image/CFG1 加速模型直接留空** — [ModelTrends](https://modeltrends.ai/ai-model-guides/negative-prompts-guide) · 教程/文章 · 许可标注:未标注
- **#1142 成人头身比控制：“6-head-tall proportions”＋adult＋slender body/long legs，等身词放在提示前半、必须配全身引构图；过度拉长时把权重降到 0.8，负面放 chibi, deformed, low body ratio** — [ビズディア（min-biz.net）](https://min-biz.net/ai-illustration-head-proportion-control/) · 教程/文章 · 许可标注:未标注
- **#1144 负面提示按用途取块而不是整串照抄：人像/手部/文字伪影/动漫/产品与室内/“默认风格漂移”六块，每次不超过约 10 词；SDXL 写具体缺陷，Midjourney 句内否定会被读成要求** — [Find Image Prompt](https://findimageprompt.com/blogs/negative-prompts-guide) · 教程/文章 · 许可标注:未标注
- **#1155 负面提示“短名单”：只留能说清理由的 5 组词（质量/模糊/手部/水印文字/JPEG 伪影），200 词巨型负面块会稀释并压掉细节；Pony 用低分 score 标签、Illustrious 用 booru 词、Flux 基本不需要** — [Prompt Builder (promptbuilderlabs.com)](https://ai.promptbuilderlabs.com/blog/negative-prompts-that-work) · 实测 · 许可标注:未标注 · 次要子分类:17.2、18.1
- **#1204 负面词先查模型支不支持：Midjourney 用 --no 且逐词独立解析、FLUX 官方建议正向描述、新版 Imagen 已去掉负面提示；支持时只写针对眼前缺陷的短列表，并按“看到什么→只改一处→检查什么”排错** — [QuestStudio Blog（queststudio.io）](https://queststudio.io/blog/negative-prompts-photorealistic-ai-images) · 实测 · 许可标注:未标注
- **#1222 负面提示按模型分开用：SDXL 只需短起步表（lowres, blurry, jpeg artifacts, watermark…），画面已干净时留空也行；Illustrious 用模型卡原表并按需删 monochrome/greyscale 或 comic/2koma；常见错误是与正向矛盾、一表通用、在正向里写 “no …”** — [Free AI Prompt Maker Blog（freeaipromptmaker.com）](https://freeaipromptmaker.com/blog/2025-11-29-stable-diffusion-negative-prompts-guide) · 实测 · 许可标注:未标注
- **#1234 体型提示词七段式：主体（性别+具体年龄+族裔+体型）→身体描述（形状词+比例+姿态）→服装与情境→风格媒介→相机参数→质量词→负面词；用“plus-size / full-figured / soft and rounded figure”这类中性词并补 realistic proportions，全身照用 2:3 或 9:16** — [The AISurf（theaisurf.com）](https://theaisurf.com/ai-image-generator-body-shape-prompt-get-perfect-results/) · 教程/文章 · 许可标注:未标注 · 次要子分类:19.1
- **#1264 坏手/多指的处理顺序：先“预防”（简单好读的手势＋手占足够像素＋负面词＋多跑几个种子），再“只重画手”（Only masked 局部重绘，蒙版留一点手腕和指缝余量）；负面词只能降低概率、不能保证五指** — [PhoneDiffusion Guides（phonediffusion.com）](https://phonediffusion.com/guides/posts/how-to-fix-bad-hands-and-extra-fingers-in-stable-diffusion) · 实测 · 许可标注:未标注 · 次要子分类:16.2
- **#1284 负面词是把 CFG 的“空提示”换成文字，不是瑕疵过滤器：按问题分组只放看到的问题（画质伪影、解剖、文字水印、不想要的画风、构图），大段复制清单会推开你想要的东西** — [Image to Prompt 博客（imagetoprompt.org）](https://imagetoprompt.org/blog/stable-diffusion-negative-prompts) · 实测 · 许可标注:未标注
- **#1294 Z-Image Turbo（6B 单流 S3-DiT）：guidance 固定 0 或 1、恰好 8 步，负面词框完全无效，要把排除项写成正向提示末尾的短句；提示词宜 80–250 词，按镜头→外貌→服装→环境→光→情绪→风格→排除项排列，文字用英文双引号且中英不混** — [MindCraft Studio Tutorial（themindstudio.cc）](https://themindstudio.cc/mindcraft/docs/tutorial/prompt-guide-z-image-turbo?lang=en) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.3、17.3
- **#1309 Qwen Image Edit Plus 不是 img2img：提示词写“操作”不写“成品描述”（Operation＋Target＋Specification＋Preservation），一次一个操作、多改就串联；非 turbo 蒸馏，默认 40 步（文字编辑可到 50，1–10 步会糊、字会乱），负面提示真的生效但只写 3–6 个针对性词** — [deAPI 博客（deapi.ai）](https://deapi.ai/blog/qwen-image-edit-plus-prompting-guide-how-to-write-edit-instructions-that-actually-work) · 教程/文章 · 许可标注:未标注
- **#1315 负面词只对“走经典 CFG 的模型”有效：SD/SDXL 用短而具体的负面词除掉反复出现的入侵物、漂移风格、杂物；FLUX 等蒸馏模型 true_cfg_scale 不大于 1 时负面词直接被忽略；bad hands 这类词并不能教会模型画手；负面词还可能和正面要求打架** — [Mediafy Studio 博客（mediafystudio.com）](https://mediafystudio.com/blog/negative-prompts-when-they-help-and-who-ignores-them/) · 实测 · 许可标注:未标注
- **#1347 负面词不是越长越好：负面文本整体变成“一个”方向，堆 20 词会把真正想避开的那一项稀释；常见定型里一半是 Danbooru 不存在或 0 件的词（mutated hands、poorly drawn hands、ugly、extra limbs 等）；EasyNegative 是 SD1.5 专用读不进 SDXL；CFG=1 时负面完全无效** — [PixAI攻略本（akaruiheya.com）](https://akaruiheya.com/negative-prompt/) · 实测 · 许可标注:未标注
- **#1395 “去 AI 味”九步里最有效的一步是删掉垃圾词：masterpiece、highly detailed、8k、award winning 在 2026 年的模型里多半是噪音，甚至把画面推向过度处理的“AI 展示图”质感；每个垃圾词换成一个具体物理细节，再配一个有名有方向的光源、一两处（最多三处）瑕疵、CFG 降到 3.5–4、负面词按模型逐条积累** — [Chickenpie（chickenpie.co）](https://chickenpie.co/feed/ai-art-direction-anti-slop-tutorial) · 实测 · 许可标注:未标注 · 次要子分类:18.1
- **#1470 判断提示词改动好不好别看一张图：同一改动配 5 个固定种子成对出图，记录“平均分/最低分/采用率/破坏率/逐 seed 胜负”；实测光线细节确实提升光的评分但不提升总采用率，把支撑点写得过细反而全部滑向“托腮”等模型偏爱的定式姿势（采用率 0%），过量负面词（含场景词）把采用率从 80% 拉到 40%** — [Realbios（realbiosx.pages.dev）](https://realbiosx.pages.dev/making/multi-seed-prompt-reproducibility/) · 实测 · 许可标注:未标注 · 次要子分类:5.1
- **#1475 负面词先查模型“到底读不读”：FLUX.2、Runway Gen-4/4.5、Seedance 2.5、ChatGPT Images、Nano Banana 与新版 Imagen 都没有负面字段（Runway 官方说写了可能适得其反），要把排除项改写成“想要什么”的正面描述（no plastic skin → visible pores, uneven natural skin tone，并放在前面）；有字段的 SD/SDXL、Midjourney --no、云端 Veo 也只写短而具体的词** — [AI Prompt Geneer（aipromptgeneer.com）](https://aipromptgeneer.com/blog/negative-prompts-every-ai-model/) · 教程/文章 · 许可标注:未标注
- **#1507 负面嵌入（negative embedding / textual inversion）只写文件名放进负面框：EasyNegative 管整体画质与配色、badhand 系专治手、FastNegative 是含手部的综合款、Deep Negative 针对解剖与配色错误；它们按底模架构训练，SD1.5 的不能用在 SDXL 上，堆太多会让画面发灰变平** — [Aituts](https://aituts.com/textual-inversion/) · 教程/文章 · 许可标注:未标注 · 次要子分类:18.1
- **#1531 FLUX.2 没有负面提示字段：把每条“不要什么”翻译成“看得见的状态”（no clutter→桌上只有一只碗；no cropped feet→全身入画、两只鞋下方露出地面；no harsh shadows→大面积散射窗光、影子边缘柔和），出错时改任务而不是加长排除清单** — [Flux AI (fluxaipro.art)](https://fluxaipro.art/blog/flux-negative-prompts) · 实测 · 许可标注:未标注 · 次要子分类:5.1、5.7
- **#1547 负面提示词按“失败模式”写而不是写情绪：bad/ugly/low quality 不是视觉属性；换成具体缺陷（手指数错、塑料皮肤、过曝高光）；同义词别重复十遍；负面用来保护构图和光而不是修补含糊的正面；80/20 原则与“先只用正面出图→找最大毛病→加一两条”迭代法** — [KROMALOCA](https://kromaloca.com/transmissions/negative-prompts-ai-image-generation) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4、18.1
- **#1563 负面提示词的机制决定它在哪儿有用：它替换 CFG 里的“空提示”基线，CFG=1 时完全失效（Flux、turbo/LCM 类默认如此），这类模型要把排除项改写成正面描述；SD/SDXL 上按“质量→解剖→风格”一次只加一类，别贴 40 词旧模板** — [Fancies.ai](https://fancies.ai/what-are-negative-prompts/) · 实测 · 许可标注:未标注 · 次要子分类:15.1、18.1
- **#1579 负面词加权会“反向推色”：SDXL 实测把 12 个常用负面词全加到 1.8，白色静物的墙变红、桌布变桃色——几乎全由 monochrome、greyscale 两个词造成（越远离黑白越饱和）；其余品质词加重则整体偏黄、线和影变重；作者 526 张统计里加权负面 ≥6 词的图 13/20 崩色，结论是负面只写几个不加权的短词** — [Debimate（debimate.jp）](https://debimate.jp/notes/generative-ai/prompt-weighting/) · 实测 · 许可标注:未标注
- **#1584 盘发＋发饰要用“背面特写”来写：先定盘发结构（低位编发盘髻、扭绳辫缠成纹理髻），再按“弧形排布的花＋点缀小花＋金属发簪”分层列发饰，并把头纱/耳饰作为边缘配角；同一提示词分别给自然语言、MJ 参数版、SD 标签版与负面词** — [AI Image Prompt Ideas（aiimagepromptideas.com）](https://aiimagepromptideas.com/prompt/bridal-braided-bun-flowers-hairstyle/) · 实测 · 许可标注:未标注 · 次要子分类:10.1、10.2
- **#1611 负面词先分清机制：扩散模型的负面框替换 CFG 的“空提示”一侧，Flux、Qwen-Image 等新模型要开 true CFG 且大于 1 才生效；Midjourney 的 --no 等于给该部分 -0.5 权重、且逐词独立解析（--no modern clothing 被读成两个词），所以“不要什么”改写成“要什么”更稳** — [aisuitex.com（aisuitex.com）](https://aisuitex.com/negative-prompting-explained-what-not-to-do/) · 教程/文章 · 许可标注:未标注
- **#1627 负面词的实测机制：负面预测是 CFG 的“减法基准”（结果＝负面预测＋(正面−负面)×cfg），SDXL 负面写 red 让红色像素从 7.3% 降到 0.8% 但红沙发 8 张全在；cfg=1.0 时负面完全不生效，Lightning 类低 cfg 模型别指望负面词** — [Yoshikawa Studio（yoshikawastudio.com）](https://yoshikawastudio.com/aigen-what-is-negative-prompt/) · 实测 · 许可标注:未标注
- **#1643 负面词按“质量基础→解剖→风格→内容→场景”五层叠加，从“low quality, worst quality, bad anatomy, watermark”精简版起步，出什么错再加对应的词；写实图排除 anime/illustration、动漫图排除 photorealistic/3d，关键负面词放前面，权重如 (bad hands:1.5)** — [Multic Guides（multic.com）](https://www.multic.com/zh/guides/negative-prompts-ai-art/) · 教程/文章 · 许可标注:未标注
- **#1659 SD 系负面词按用途分三套底板（人像/风景/动漫），质量负面加权 1.4；正面权重控制在 0.5–1.5、少量使用，CFG 7–9、25–35 步为常用平衡点；SDXL/SD3.5 更吃自然语言、对质量标签依赖更低** — [ImageToPrompt（imagetoprompt.dev）](https://www.imagetoprompt.dev/zh/blog/stable-diffusion-tishi-ci-zhinan/) · 教程/文章 · 许可标注:未标注

### 18.3 分级与尺度标签(1)

- **#335 分级标签是最强单标签：general / sensitive / nsfw / explicit** — [SirenRender Illustrious Prompt Guide（rating tag）](https://prompts.sirenrender.com/illustrious/prompt-guide/) · 实测 · 许可标注:未标注

### 18.9 其他/待细分(1)

- **#550 Risograph 常见失败与修法：颜色超过两种→重复“只两种油墨加纸色”；太干净→要错位、不匀墨、纸尘；错位太大→加 subtle** — [Naviya Blog: Risograph Print AI Prompts](https://www.naviya.chat/en/blog/risograph-print-ai-prompts) · 教程/文章 · 许可标注:未标注

## 19 年龄与体型锚点(34 条)


### 19.1 成年角色锚点(25)

- **#4 成年角色锚点与负面词（避免学生/低龄漂移）** — [Promgrammer Camera Angles](https://www.promgrammer.com/en/guides/camera-angles) · 实测 · 许可标注:未标注 · 次要子分类:18.2
- **#171 成年脸锚点：1woman / 1lady / mature female 与负面年龄词** — [スタジオ真榊 画像生成プロンプト大辞典（illustrious向け）（ネガティブ）](https://studiomasakaki.com/articles/10051055/) · 教程/文章 · 许可标注:未标注 · 次要子分类:18.2
- **#336 成年锚点实测：1girl 最显小，mature female 明确是成年女性** — [SirenRender Illustrious Prompt Guide（adult tag）](https://prompts.sirenrender.com/illustrious/prompt-guide/) · 实测 · 许可标注:未标注
- **#917 成人年龄与身高锚点：years-old 数字 + young adult / middle-aged / senior + adult face, defined jawline, subtle smile lines；高个用 statuesque / tall stature 并用门框做比例尺（the door reaches her shoulder）；小个子用 short stature, small frame 并用柜台做比例尺（the counter reaches her chest）** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/age-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#976 成年年龄档命中实测（同模板只换年龄词，每档 10 张）：22 岁 9 / 28 岁 7 / 35 岁 4（普遍像 27–30）/ 45 岁 2（多像 30 出头甚至 25）/ 55 岁 7（偶尔老过头）——两头准中间松；修正：数字 + 2–3 个与年龄强绑定的外貌词（眼角细纹、浅法令纹、颈部纹路、白发比例），35 岁 4→7/10；再上参考图 8/10；“成熟稳重”等虚词无效** — [FlowPix AI 提示词工程](https://www.flowpixai.com/prompt-engineering/aimtznld.html) · 实测 · 许可标注:未标注
- **#1116 成年锚点词组与头身比阈值：用 1woman/1man＋adult_face＋adult_proportions 起手代替 1girl/1boy；审核以头肩比≥1:2、头身比≥1:2.5 视为明确成年比例** — [JuicyChat Wiki](https://wiki.juicychat.ai/art-generation-guidelines/images-and-media) · 教程/文章 · 许可标注:未标注
- **#1270 “看起来像成年人”的三条避坑线：避免头身比过小、身体完全没有发育且四肢短小、过于幼态的大眼脸；判断标准是“第一眼看就像 18 岁以上”，模型天生偏幼态，出图偏小就用“Redraw this character as an adult… Mature … art style”重画** — [Xoul.AI Official Documentation（GitBook）](https://xoul-ai-official-documentation.gitbook.io/xoul.ai-official-guide/navigation-and-information/moderation-overview/content-policies-in-detail) · 教程/文章 · 许可标注:未标注 · 次要子分类:8.1
- **#1285 人物身份锚点按“年龄段＋脸部细项＋发型＋体型一个主词”写：写 early 30s 这类明确成年年龄段，再拆眉形、鼻梁、唇形、下颌、雀斑等脸部线索，体型只选一个不要矛盾** — [ZenCreator Help Center（help.zencreator.pro）](https://help.zencreator.pro/articles/12021250-prompting-people-how-to-write-strong-prompts-and-negative-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:19.2
- **#1301 体型别用单个类别词（athletic / petite / tall）：模型会回到训练集的“平均体型”，要叠 3–5 个可见解剖描述＋比例锚点（narrow hip-to-shoulder ratio、long limbs relative to torso）＋强度副词（slightly / noticeably / prominently），再加 realistic proportions 约束；成年年龄段与体型锚点放在主体后第一位** — [PicassoIA Blog（blog.picassoia.com）](https://blog.picassoia.com/how-to-prompt-for-different-body-types-in-ai-art) · 教程/文章 · 许可标注:未标注 · 次要子分类:19.2
- **#1348 成年模特身材比例词实测（z-image-turbo）：tall、very tall、small head、small face、8/9 head proportions 都几乎无效，“8 head proportions”甚至出过画出 8 个头的图；long legs 只会换成露腿的服装；最有效的是 long legs＋high heels 这类“让腿看起来更长的条件”** — [Kawaii Prompt Lab（kawaiipromptlab.com）](https://kawaiipromptlab.com/en/tips/model-body-proportions-test/) · 实测 · 许可标注:未标注 · 次要子分类:4.1、6.7
- **#1363 矮小种族（半身人、侏儒）怎样画成成年人：模型把“矮、圆脸、大眼、光滑皮肤”这一串特征整体联想成幼态，一个弱的 adult 投票输给四个相关的显小投票；要堆至少三个“只有成年人才有”的硬锚点（胡须、白发、皱纹纹理），全身图写 adult head-to-body proportions 并用道具显示比例，避开 cute/tiny/little/button nose 等词** — [Arcane Portraits（arcaneportraits.com）](https://arcaneportraits.com/learn/halfling-gnome-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4、13.1
- **#1396 让成年人物“看得出是 50 岁”而不是显嫩或变老态：写具体的组织变化（颊部略瘦、下颌线稍软、上眼睑轻微下垂、静止时也有的细碎鱼尾纹、几道浅抬头纹、法令纹略深、颈部细纹、手和前臂的皮肤），再写 natural healthy middle age, not frail or elderly、主体发色只在太阳穴有少许灰；皱纹要顺着解剖结构、深浅间距不一，禁止“刻出来的均匀皱纹”** — [Dodas Jagušák（dodasjagusak.com）](https://dodasjagusak.com/ai-aging-film.html) · 教程/文章 · 许可标注:未标注
- **#1412 同一个五十多岁的角色换画风时，先写“几头身”再写形状语言、最后写渲染：写实 7.5 头身、动画约 5.5 头身、Q 版 2 头身；大眼画风最容易把年龄拉低，必须同时写明年龄＋一个年龄标记（laugh lines、crow's feet、short gray crop），否则五十多岁会回到二十岁的脸** — [FLORA](https://flora.ai/articles/character-art-styles) · 实测 · 许可标注:未标注 · 次要子分类:8.1
- **#1444 GPT Image 2 女性人像的成年锚点与“整体比例”写法：用 adult female character、20-year-old woman、mature natural face shape、mature temperament 先锚定成年，再把“单独强调某个身体部位”改成 balanced overall figure、natural shoulder-waist line、healthy fullness、soft S-shaped posture 这种全身节奏描述；欲望词换审美词，审核更稳、比例更自然** — [Vigener Blog（vigener.ai）](https://vigener.ai/en/blog/gpt-image-2-safe-female-portrait-prompts) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1、19.2
- **#1460 写“30 多岁的女性”或“中年职业人士”时模型会给出 25–65 岁不等的平均脸：年龄要用精确区间（early 40s、35-year-old）再配“看得见的年龄线索”（鬓角少量银丝、浅浅的额纹、笑纹、眼下细纹理），同时写骨骼结构和皮肤微质感，把搜索空间收窄** — [Starkie AI（starkie.ai）](https://starkie.ai/articles/ai-image-prompts-realistic-faces) · 实测 · 许可标注:未标注 · 次要子分类:7.2、15.1
- **#1492 年龄一定写成明确数字作主锚点，再补“与该年龄相称、不超过它”的皮肤证据；模型的“默认脸”年龄压在 22–35 岁，不写就回到中心；40 岁写深纹和塌陷会变 55 岁，年轻成人只需淡纹和细微质感** — [1777.studio](https://1777.studio/prompts/anti-default-face-director) · 教程/文章 · 许可标注:未标注
- **#1524 成年体型按十组“基础词＋视觉线索”挑：苗条、普通匀称、运动、肌肉、丰满曲线、大体重、瘦长、敦实、沙漏、中性；先选一组的基础词，再从同组挑两三条看得见的线索，别跨组混写，年龄用“具体年代的成年人”单独锚定** — [PODgram.ai Docs](https://docs.podgram.ai/prompting-guide/vocabulary-help/describing-body-type) · 教程/文章 · 许可标注:未标注 · 次要子分类:19.2
- **#1548 大码（plus-size）成年人物别把身体“写没了”：写具体成年年龄与身体关系（肩与髋、腰腹、上臂、腿的比例），先出一张中性全身“体型母版”批准比例，再在正面/45°/背面/坐或走四视图里重复同一段比例语言，并明确写 no waist slimming, no elongated legs** — [Astria](https://www.astria.ai/articles/features/plus-size-models/) · 实测 · 许可标注:未标注 · 次要子分类:6.7、19.2
- **#1564 成年角色跨镜头“年龄漂移”的防法：别只写一个数字（32 years old），配一小组可见特征（成人面部比例、发型、法令纹浅痕等）存成固定“身份块”每镜复用；不要把 young/mature/youthful 这类主观词混在一句里，也别写“年轻的脸＋深皱纹”这种矛盾目标** — [RemoteWorkStack](https://remoteworkstack.net/how-to-fix-ai-characters-changing-age-during-a-video/) · 实测 · 许可标注:未标注 · 次要子分类:10.1
- **#1580 改人物身高别写“高一点/矮一些”：给具体数值（cm）或头身比（成年人约 7 头身），写清“保留脸、服装、姿态、场景不变”和“头部大小固定、躯干与腿按成人正常比例拉长或缩短”；双人写各自身高和身高差，按人物而不是按性别标签描述** — [2048 AI 社区（2048ai.net）](https://2048ai.net/698c441254b52172bc5b1e10.html) · 教程/文章 · 许可标注:未标注 · 次要子分类:6.1、6.6
- **#1596 写实成年人全身像把头身比卡在 6.5:1 到 7.5:1，并同时写“从头顶到脚底完整入画”和“双脚踩地”：比例失控（像大头娃娃）和脚悬空是全身图最常见的两个翻车点，出图后先查这两项** — [Perseworks 追光工坊（perseworks.ai）](https://perseworks.ai/learn/head-body-ratio) · 教程/文章 · 许可标注:未标注 · 次要子分类:2.4
- **#1612 成年默认画像写进 Skill：默认“30 岁左右、轻熟气质、明确成年人”，但有参考人物时以参考图的年龄观感和可见体型为准——不从图断言精确年龄、不自动改年龄、不把年轻化或重塑身材当成“修图质量提升”；体型用中性写实的整体比例词，不写低俗化描述** — [大神K（dashenk.com）](https://dashenk.com/2026/10/06/%e3%80%90%e8%bd%bb%e7%86%9f%e5%a5%b3%e3%80%91%e5%9b%be%e7%89%87%e7%94%9f%e6%88%90-skill/) · 教程/文章 · 许可标注:未标注
- **#1628 把画风偏幼的原作角色画成成年人：在 Illustrious/WAI 上依次加 (tall female:1.4)、mature female（可加到 1.4）、broad shoulders，负面加 young 等低龄词；角色太热门压不住时把角色名标签降权到约 0.6，再按需调身材比例** — [Charsnap Docs（charsnap.gitbook.io）](https://charsnap.gitbook.io/charsnap/basics-for-everyone/image-generation/genning-adult-characters) · 教程/文章 · 许可标注:未标注
- **#1644 写实人像的成年感锚点：用年龄段（late 20s、early 40s）而非精确岁数，配“mature facial structure”“faint smile lines”“subtle forehead and eye lines”等可见特征，负面加 youthful face 等偏年轻外观词；不写这些模型会默认偏年轻** — [Fiddl.art Blog（fiddl.art）](https://fiddl.art/blog/en/ai-portrait-prompts) · 实测 · 许可标注:未标注 · 次要子分类:15.1
- **#1660 成年小个子角色：先写 petite（必要时补 short stature），紧跟人数写 adult woman / young adult / 20s 锁成年；必须用全身构图并放门框、厨房台面、高脚椅等“身高标尺”，cm 数字只是相对提示；体型只再加一个词** — [プロンプタ（prompta.jp）](https://www.prompta.jp/guides/short-height-petite-prompt) · 教程/文章 · 许可标注:未标注 · 次要子分类:19.2

### 19.2 体型词汇(8)

- **#914 体格差（≠身高差）：身高是纵向差，体格差 = 纵 + 横 + 肌肉量；body size difference + build difference + broad shoulders vs narrow shoulders + muscle mass contrast，各带 1.35–1.45 权重；负面 same body type / identical builds / equal body sizes** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/body-size-difference-prompt-guide) · 教程/文章 · 许可标注:未标注 · 次要子分类:15.2、18.2
- **#918 成人体型梯度：瘦肌 lean muscular build, slim waist → 肌肉 muscular build, defined forearms, v-taper → 壮硕 very muscular, burly, bodybuilder, thick neck；丰满 plump:1.1–1.3, heavyset, plus-size, soft body, soft cheeks；服装配合：rolled up sleeves / button-up shirt 显前臂，a-line dress / long cardigan / wide-leg pants 配丰满** — [プロンプタ (prompta.jp)](https://www.prompta.jp/guides/muscular-prompt-guide) · 教程/文章 · 许可标注:未标注
- **#975 体型只描述不评价：带评判色彩的词会被模型放大成刻板夸张形象；换坐标写——量感词（高挑、修长、中等个子、娇小）+ 体格词（匀称、健美、体格结实、线条清晰）+ 剪裁适配词（落肩、直筒、高腰、A 字裙摆、九分裤长），让版型替你说明体型；“匀称”最安全但信息量最少，只垫底；取向模糊的词宁可不用** — [FlowPix AI 提示词工程](https://www.flowpixai.com/prompt-engineering/aihhtm.html) · 教程/文章 · 许可标注:未标注
- **#1075 成人体型六要素与顺序：体格轴（slender/athletic/muscular/curvy/plus-size，放最前）→ 身高轴（tall/average height/towering）→ 部位形容（broad shoulders、long legs）→ 骨架量（toned body、well-built）→ 年龄感（adult in her thirties 等形容词比数字稳）→ 能展示体型的构图（full body shot）；对立的瘦系词放负面** — [プロンプタ](https://www.prompta.jp/guides/body-type-prompt-guide) · 实测 · 许可标注:未标注
- **#1156 跨图保持角色身高与比例：区分“身份线索”和“比例线索”，先出一张中性全身参考（平视、腰/胸高机位、手脚入画），固定特征句＋只换场景，按头顶/地面线对齐比较下巴、肩、肘、腰、膝、踝** — [Celeb Meadow](https://celebmeadow.com/how-to-keep-ai-character-size-and-proportion-consistent-across-images/) · 教程/文章 · 许可标注:未标注 · 次要子分类:1.5、19.1
- **#1187 体型词实测（z-image-turbo，24 条件×3 种子）：变胖方向好控（curvy<plump/thick<chubby<fat/bbw），变瘦只有 skinny 有效；hourglass、pear-shaped 等复合描述和身高数字全部无效，short 会变成短发** — [Kawaii Prompt Lab（kawaiipromptlab.com）](https://kawaiipromptlab.com/en/tips/body-type-control-test/) · 实测 · 许可标注:未标注
- **#1207 成人体型：先选一个基础体型词，再加一两个可见细节；身体比例相关描述会把景别拉成全身，非评判性形状词（toned、broad、soft）比带情绪的词更不容易夸张** — [Ideogram Docs（docs.ideogram.ai）](https://docs.ideogram.ai/prompting/vocabulary/describing-body-type) · 教程/文章 · 许可标注:未标注
- **#1380 7 个模型同一句“女性全身棚拍”实测：不写年龄体型时 7 个模型都给 25–40 岁、偏瘦或中等身材的同一类“默认人”；attractive 只改妆发修图不改比例，curvy 是唯一让 7 个模型都变丰满的词，强调单一部位的词只有 1 个模型照做；体型要写形状并逐张检查** — [DreamPixelForge（dreampixelforge.com）](https://www.dreampixelforge.com/blog/ai-image-generators-realistic-people) · 实测 · 许可标注:未标注 · 次要子分类:19.1

### 19.9 其他/待细分(1)

- **#973 男模特男性感三组词，每组只挑一两个、总量 ≤6：骨架（宽肩 9/10、肩宽腰窄 8/10 配大衣西装必写；高大魁梧 4/10 易变胖、虎背熊腰 2/10 变中年壮汉）→ 面部（胡型是总闸：方下颌 9/10、短胡茬 8/10、络腮胡 6/10 易成美式工装、山羊胡 3/10 易演反派；加短胡茬过审 15/20 vs 不加 8/20）→ 气质（松弛感 7/10、钝感 6/10，叠词易油腻、硬汉易变凶）** — [FlowPix AI 提示词工程](https://www.flowpixai.com/prompt-engineering/sNmtzz.html) · 实测 · 许可标注:未标注
