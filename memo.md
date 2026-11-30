# Teardown · Harvey (AI cho ngành luật)

Họ tên: Nguyễn Quang Thành · Mã học viên: 2A202604085 · Vì sao chọn sản phẩm này: Mình chọn sản phẩm vì lần đầu nghe tới nó, chưa có thông tin gì, như vậy vừa thêm thách thức cho một ngành chưa biết.

## §1. Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao là nước đi lớn | Link |
|---|---|---|---|---|
| 11/2022 | Harvey ra khỏi chế độ ẩn, gọi vốn hạt giống 5 triệu USD do OpenAI Startup Fund dẫn đầu. Sản phẩm tự giới thiệu là "copilot cho luật sư". | Chỉ khoảng một tuần trước khi ChatGPT ra mắt (30/11/2022). Công ty vừa thành lập. Quỹ OpenAI cho các công ty được đầu tư dùng sớm model mới. | Harvey đặt cược ngay từ đầu vào một ngành hẹp (luật) thay vì làm trợ lý viết chung, và được dùng sớm model của OpenAI. | [LawNext](https://www.lawnext.com/2022/11/stealth-legal-ai-startup-harvey-raises-5m-in-round-led-by-openai.html), [TechCrunch](https://techcrunch.com/2022/11/23/harvey-which-uses-ai-to-answer-legal-questions-lands-cash-from-openai/) |
| 02/2023 | Allen & Overy (hãng luật lớn ở London, nay là A&O Shearman) trở thành hãng luật đầu tiên ký hợp tác ra mắt với Harvey và đưa Harvey vào các văn phòng toàn cầu. | ChatGPT vừa gây sốt, các hãng luật vừa tò mò vừa lo về độ chính xác và bảo mật. A&O nói luật sư vẫn phải kiểm lại mọi kết quả Harvey đưa ra. | Đổi nhóm khách sang các hãng luật lớn: có một khách hàng uy tín làm "bảo chứng", mở đường bán cho các hãng luật lớn khác. | [A&O Shearman](https://www.aoshearman.com/en/news/ao-announces-exclusive-launch-partnership-with-harvey), [Fortune](https://fortune.com/2023/02/15/a-i-chatbot-law-firm-contracts-allen-and-overy/) |
| 11/2024 | Nâng cấp Vault (kho tài liệu của khách): thêm các quy trình dựng sẵn, như trích điểm chính trong hợp đồng M&A, SPA, MSA. Nối Vault với Assistant để hỏi thẳng trên tài liệu của khách. | Các model nền đã tóm tắt và hỏi đáp trên tài liệu khá tốt. Tóm tắt một tài liệu đơn lẻ không còn là điểm khác biệt. | Chuyển từ "ô chat trả lời câu hỏi luật" sang làm việc trên dữ liệu riêng của khách và theo quy trình nghề luật. | [Harvey blog](https://www.harvey.ai/blog/introducing-the-next-version-of-vault) |
| 03/2025 | Ra mắt Agents trong Harvey: các quy trình dạng tác tử (agent) làm việc nhiều bước cùng luật sư, cho ra sản phẩm công việc cụ thể. | Tháng 02/2025 Harvey vừa gọi 300 triệu USD vòng D, định giá 3 tỷ USD, do Sequoia dẫn đầu. Các model có khả năng suy luận nhiều bước vừa mạnh lên. | Chuyển giá trị từ "trả lời một câu" sang "làm xong một đầu việc nhiều bước". Đây là lớp quy trình, khó để model nền tự làm thay. | [Harvey blog](https://harvey.ai/blog/introducing-harvey-agents), [Fortune (vòng D)](https://fortune.com/2025/02/12/legal-ai-startup-harvey-300-million-series-d-funding-3-billion-valuation-sequoia/) |
| 05/2025 | Thêm model của Anthropic và Google bên cạnh OpenAI. Harvey chọn model theo từng loại việc pháp lý. | Harvey tự đo trên bộ chấm BigLaw Bench: trong chưa đầy một năm đã có 7 model, gồm 3 model không phải của OpenAI, vượt hệ thống Harvey ban đầu. | Bớt phụ thuộc vào một hãng model, dù OpenAI là nhà đầu tư. Giá trị của Harvey nằm ở lớp trên model, không nằm ở model. | [Harvey blog](https://www.harvey.ai/blog/expanding-harveys-model-offerings), [TechCrunch](https://techcrunch.com/2025/05/13/anthropic-google-score-win-by-nabbing-openai-backed-harvey-as-a-user/) |
| 06/2025 | Liên minh chiến lược với LexisNexis: đưa luật gốc của Mỹ (án lệ, đạo luật) và Shepard's Citations vào Harvey. Hai bên cùng làm quy trình soạn đơn đề nghị bác đơn kiện (motion to dismiss) và đơn đề nghị phán quyết tóm tắt (motion for summary judgment). | Quỹ đầu tư của RELX, công ty mẹ của LexisNexis, đã góp vốn vào Harvey. Câu trả lời pháp lý cần dẫn nguồn đáng tin, đây là điểm yếu của model nền. | Có thêm lớp dữ liệu pháp lý có bản quyền và lòng tin mà hãng model khó tự có. Biến một đối thủ tiềm năng thành đối tác. | [LexisNexis](https://www.lexisnexis.com/community/pressroom/b/news/posts/lexisnexis-and-harvey-announce-strategic-alliance-to-integrate-trusted-high-quality-ai-technology-and-legal-content-and-develop-advanced-workflows), [LawNext](https://www.lawnext.com/2025/06/legal-ai-platform-harvey-to-get-lexisnexis-content-and-tech-in-new-partnership-between-the-companies.html) |
| 06/2026 → 09/2026 | Harvey tự phát triển dòng model nền riêng cho ngành luật, đặt cạnh các model thuê ngoài. Mục tiêu nêu ra: rẻ hơn, kiểm soát bảo mật chặt hơn, và giúp hãng luật xây và *sở hữu* model chuyên biệt của riêng mình. Tháng 09/2026, Harvey công bố model open-weight đầu tiên đã qua bước post-train, ra bộ chấm Harvey LAB, và gọi thêm 550 triệu USD (định giá 15,5 tỷ USD). | Ngày 03/02/2026 Anthropic vừa ra plugin pháp lý cho Claude Cowork. Harvey cho biết 80% hãng luật trong Am Law 100 (100 hãng luật Mỹ có doanh thu lớn nhất) đang dùng Harvey. | Đảo chiều so với 05/2025: từ chỗ chỉ đứng trên model của người khác, Harvey bắt đầu tự làm lại lớp model. Họ cũng định đổi "dữ liệu riêng của khách" thành model riêng của khách. | [Non-Billable](https://www.nonbillable.co.uk/news/harveys-building-its-own-legal-ai-foundation-model), [Harvey blog (09/2026)](https://www.harvey.ai/blog/harvey-raises-dollar550m-at-a-dollar155b-valuation-to-help-legal-teams-own-their-intelligence) |

## §2. JTBD và bốn lực

**Người dùng chính:** luật sư cấp dưới (associate) ở các hãng luật lớn làm mảng doanh nghiệp và giao dịch (M&A, tài chính), cùng đội pháp chế nội bộ của tập đoàn lớn. Họ là người trực tiếp làm việc với Harvey. Người quyết định mua là partner và ban lãnh đạo hãng. Một review của đối thủ nhận xét Harvey được làm cho "giao dịch khối lượng lớn ở hãng lớn", không hợp với hãng nhỏ ([Eve Legal](https://www.eve.legal/blogs/harvey-ai-review)). Đây là review từ một đối thủ nên có thể thiên lệch.

**JTBD chính:**

> "Khi khách hàng giao một thương vụ M&A có phòng dữ liệu hàng trăm hợp đồng và hạn chót gấp, tôi muốn có ngay bản rà soát đợt đầu chỉ ra điều khoản rủi ro, kèm trích dẫn đúng chỗ trong tài liệu gốc, để tôi dồn thời gian vào kiểm lại và tư vấn, kịp hạn, và không bị partner hay khách hàng bắt lỗi."

**Trước đây người dùng làm việc này bằng cách nào:** các luật sư cấp dưới và trợ lý luật (paralegal) đọc tay từng hợp đồng, chép điểm chính vào bảng tính hoặc bản ghi nhớ rà soát (diligence memo), rồi partner đọc lại. Khi cần tra án lệ hay luật thì dùng Westlaw hoặc LexisNexis. Khi khối lượng quá lớn thì thuê thêm người hoặc thuê ngoài. *(Giả định, dựa trên cách làm phổ biến của ngành. Các case study bên dưới mô tả đúng bước "rà soát đợt đầu" mà Harvey thay thế.)*

**Bốn lực:**

| Lực | Câu hỏi | Với Harvey | Nguồn |
|---|---|---|---|
| Đẩy | Cách cũ có điều gì phiền? | Đọc tay rất chậm và tốn kém. Ví dụ, Bridgewater mất 2 ngày để phân tích một hợp đồng nhà cung cấp. SUSE trước đây phải trả phí thuê luật sư ngoài cho mỗi lần rà soát thương vụ. Khách hàng thì ngày càng ép phí và hạn chót. | [Bridgewater](https://www.harvey.ai/customers/bridgewater), [SUSE](https://www.harvey.ai/customers/suse) |
| Kéo | Sản phẩm này hút người dùng ở điểm nào? | Nhanh hơn nhiều: Bridgewater giảm từ 2 ngày xuống 2 giờ, SUSE giảm 73% thời gian rà soát thủ công và tiết kiệm tới 80.000 bảng phí luật sư ngoài cho một thương vụ. Ngoài ra Harvey làm việc trên tài liệu riêng của khách (Vault), có quy trình dựng sẵn theo nghề luật, có dẫn nguồn luật từ LexisNexis, và được các hãng uy tín như A&O dùng làm "bảo chứng". *(Các con số do Harvey tự công bố.)* | [Bridgewater](https://www.harvey.ai/customers/bridgewater), [SUSE](https://www.harvey.ai/customers/suse), [§1](#1-timeline) |
| Thói quen | Điều gì giữ người dùng ở cách cũ? | Hãng luật tính phí theo giờ, nên làm nhanh hơn có thể đồng nghĩa với ít giờ tính phí hơn. Ngay khi ra mắt, A&O đã phải nói Harvey sẽ không làm giảm giờ tính phí. Luật sư quen với Westlaw, Lexis và Word. Nhiều luật sư không quay lại dùng sau buổi đào tạo: chính Harvey liệt kê "luật sư sẽ không dùng nó" là một rào cản và khuyên các hãng đo xem luật sư có tự quay lại dùng không. | [Fortune 02/2023](https://fortune.com/2023/02/15/a-i-chatbot-law-firm-contracts-allen-and-overy/), [Harvey: rào cản](https://www.harvey.ai/blog/legal-ai-adoption-barriers), [ABA Journal](https://abajournal.com/web/article/law-firms-moving-quickly-on-ai-weigh-benefits-with-risks-and-unknowns) |
| Nỗi lo | Người dùng lo gì khi đổi sang sản phẩm này? | (1) AI bịa: trong vụ Mata v. Avianca (2023), luật sư bị toà phạt vì nộp án lệ giả do ChatGPT bịa ra. Harvey phải tự công bố tỷ lệ bịa của mình. (2) Lộ dữ liệu mật của khách hàng. (3) Trách nhiệm nghề nghiệp vẫn thuộc về luật sư: A&O nói mọi kết quả đều phải có luật sư kiểm lại. (4) Giá cao, không công bố công khai; review của một đối thủ gọi đây là khoản "sáu chữ số mỗi năm". | [Mata v. Avianca](https://en.wikipedia.org/wiki/Mata_v._Avianca,_Inc.), [Harvey: tỷ lệ bịa](https://www.harvey.ai/blog/biglaw-bench-hallucinations), [Eve Legal](https://www.eve.legal/blogs/harvey-ai-review) |

**Lực mạnh nhất: nỗi lo.** Với hãng luật, một trích dẫn sai hay một lần lộ dữ liệu khách hàng có thể khiến họ bị toà phạt và mất khách, thiệt hại lớn hơn nhiều so với số giờ tiết kiệm được. Vì vậy nỗi lo quyết định hãng có dùng AI hay không. Nhưng chính nỗi lo này cũng là lý do hãng chọn Harvey thay vì ô chat miễn phí như ChatGPT: phần lớn nước đi ở §1 nhắm vào việc giảm nỗi lo, chứ không phải làm AI thông minh hơn. Đó là khách hàng uy tín làm bảo chứng (A&O), kho tài liệu riêng (Vault), dẫn nguồn có kiểm chứng (LexisNexis) và tự công bố tỷ lệ bịa. Khác với ví dụ Chegg, ở đây ô chat miễn phí *không* kéo được người dùng đi, vì nó không giải quyết được nỗi lo.

## §3. Wrapper hay moat

### Bậc 1 · Bóc lớp

| Lớp | Có? | Bằng chứng |
|---|---|---|
| Model nền | Có, **đi thuê**. Có một lần tinh chỉnh riêng | Ban đầu dùng model của OpenAI. Năm 2024, Harvey cùng OpenAI huấn luyện một model riêng trên án lệ Mỹ: luật sư từ 10 hãng lớn chấm thử và chọn kết quả của model này thay vì GPT-4 trong 97% trường hợp ([OpenAI](https://openai.com/index/harvey/)). Từ 05/2025, Harvey dùng thêm model của Anthropic và Google ([Harvey](https://www.harvey.ai/blog/expanding-harveys-model-offerings)). Từ 06/2026, Harvey lại tự phát triển model pháp lý riêng, và đến 09/2026 công bố model open-weight đầu tiên đã qua post-train ([Non-Billable](https://www.nonbillable.co.uk/news/harveys-building-its-own-legal-ai-foundation-model), [Harvey](https://www.harvey.ai/blog/harvey-raises-dollar550m-at-a-dollar155b-valuation-to-help-legal-teams-own-their-intelligence)). |
| Giao diện và prompt | Có | Assistant là ô chat hỏi đáp pháp lý, có kèm trích dẫn. Đây là lớp đầu tiên Harvey bán cho A&O năm 2023 ([A&O Shearman](https://www.aoshearman.com/en/news/ao-announces-exclusive-launch-partnership-with-harvey)). |
| Quy trình | Có | Có các quy trình dựng sẵn cho nghề luật, như trích điểm chính từ hợp đồng M&A, SPA, MSA ([Vault, 11/2024](https://www.harvey.ai/blog/introducing-the-next-version-of-vault)). Agents làm việc nhiều bước ([03/2025](https://harvey.ai/blog/introducing-harvey-agents)). Cùng LexisNexis làm quy trình soạn đơn đề nghị bác đơn kiện (motion to dismiss) ([LexisNexis](https://www.lexisnexis.com/community/pressroom/b/news/posts/lexisnexis-and-harvey-announce-strategic-alliance-to-integrate-trusted-high-quality-ai-technology-and-legal-content-and-develop-advanced-workflows)). |
| Tích hợp vào việc hằng ngày | Có | Có add-in trong Word và tích hợp với Microsoft ([12/2024](https://www.harvey.ai/blog/announcing-harvey-integrations-with-microsoft)). Kết nối với iManage, hệ thống quản lý tài liệu (DMS) phổ biến ở các hãng luật lớn: lấy tài liệu vào Harvey rồi xuất ngược lại kèm lịch sử phiên bản ([08/2025](https://www.harvey.ai/blog/harveys-imanage-integration)). Có cả NetDocuments. |
| Dữ liệu riêng của khách | Có, nhưng **dữ liệu thuộc về khách** | Vault chứa tài liệu thương vụ và mẫu văn bản của chính hãng luật. Harvey cam kết không dùng dữ liệu khách để huấn luyện model ([Harvey](https://www.harvey.ai/blog/how-harvey-manages-customer-data)). Vì vậy Harvey không tích luỹ được dữ liệu chung từ nhiều khách. Lợi thế ở đây là khách *đã chất* dữ liệu và quy trình riêng vào Harvey, nên ngại chuyển đi. Ngoài ra Harvey có dữ liệu luật có bản quyền thuê từ LexisNexis. |
| Cách đánh giá chất lượng | Có | Harvey tự làm bộ chấm BigLaw Bench. Đề do đội nghiên cứu pháp lý gồm các luật sư từng làm ở hãng lớn soạn, dựa trên "việc thật được tính phí" ([Harvey](https://www.harvey.ai/blog/introducing-biglaw-bench)). Harvey cũng tự công bố tỷ lệ bịa ([Harvey](https://www.harvey.ai/blog/biglaw-bench-hallucinations)). |
| Kênh và lòng tin | Có | Khách đến chủ yếu qua bán hàng trực tiếp cho hãng lớn, mở đầu bằng A&O. Có chứng nhận SOC 2 Type II, ISO 27001, ISO 42001, và các model không lưu dữ liệu khách ([Trust center](https://trust.harvey.ai/)). Có đối tác LexisNexis, và quỹ của RELX là nhà đầu tư. |
| Phụ thuộc model | **Thấp** | Harvey tự gọi mình là "đa model theo thiết kế" ([03/2026](https://www.harvey.ai/blog/why-harvey-is-multi-model-by-design)). Harvey tự chấm: trong chưa đầy một năm đã có 7 model vượt hệ thống Harvey ban đầu, nên đổi model là chuyện bình thường ([05/2025](https://www.harvey.ai/blog/expanding-harveys-model-offerings)). |

**Nối với §2:**
- Lớp **quy trình** và **tích hợp** giúp làm JTBD tốt hơn: rà soát đợt đầu ngay trong Vault, rồi xuất kết quả về iManage hoặc Word.
- Lớp **cách đánh giá chất lượng** cộng với **lòng tin** (chứng nhận bảo mật, dẫn nguồn từ LexisNexis) đánh thẳng vào **nỗi lo**, lực mạnh nhất ở §2.
- Lực giữ khách ở lại mạnh nhất đến từ **dữ liệu riêng và quy trình riêng** khách đã dựng trong Harvey.

### Bậc 2 và 3 · Thử "model ngày mai" và "chép trong 6 tháng"

| Lớp | Model ngày mai (nếu model nền tự làm được tính năng chính) | Chép trong 6 tháng |
|---|---|---|
| Giao diện và prompt (Assistant hỏi đáp luật) | **Bù model yếu.** Model nền đã tự trả lời câu hỏi pháp lý và tóm tắt hợp đồng khá tốt. | Chép ngay. Ô chat nào cũng làm được. |
| Model riêng (model án lệ năm 2024, model pháp lý riêng năm 2026) | **Model năm 2024 là bù model yếu.** Harvey tự thừa nhận model đa dụng mới đã vượt hệ thống cũ của mình, và họ chuyển sang dùng đa model. Model năm 2026 được làm vì lý do khác là chi phí, bảo mật, và để hãng luật sở hữu model riêng. Các lý do này *có thể* bền, nhưng chưa có bằng chứng kết quả. | Model năm 2024 không cần chép, vì model mới đã làm tốt hơn. Với model năm 2026, đối thủ có thể tự post-train một model open-weight. Cái khó chép là dữ liệu do luật sư gán nhãn và bộ chấm đi kèm. |
| Quy trình nghề luật (Vault workflows, Agents) | **Bền một phần.** Model không tự biết hãng luật rà soát M&A theo các bước nào và giao kết quả cho ai. Nhưng tác tử (agent) đa dụng đang làm được việc nhiều bước. | **Chép được một phần.** Ngày 03/02/2026, Anthropic ra plugin pháp lý cho Claude Cowork làm rà soát hợp đồng, theo dõi tuân thủ và phân loại NDA. Cổ phiếu Thomson Reuters và RELX giảm mạnh ngay sau đó ([LawNext](https://www.lawnext.com/2026/02/anthropics-legal-plugin-for-claude-cowork-may-be-the-opening-salvo-in-a-competition-between-foundation-models-and-legal-tech-incumbents.html), [Bloomberg Law](https://news.bloomberglaw.com/ip-law/anthropic-sends-legal-tech-market-warning-with-launch-of-ai-tool)). Phần khó chép là quy trình riêng mỗi hãng luật đã tự dựng trên Harvey. |
| Tích hợp (Word, iManage, NetDocuments) | **Bền.** Model không tự vào được kho tài liệu của hãng luật. | **Dễ chép về kỹ thuật** (vài tháng là xây xong một kết nối). Khó hơn ở chỗ phải được bộ phận IT và bảo mật của hãng luật duyệt cho kết nối. |
| Dữ liệu riêng trong Vault | **Bền.** Model không có tài liệu thương vụ của khách. | Đối thủ không lấy được dữ liệu này. Nhưng dữ liệu thuộc về khách, nên khách mang đi được. Thứ giữ khách là công sức họ đã bỏ ra để dựng mọi thứ trong Harvey, chứ không phải độc quyền dữ liệu. |
| Nguồn luật có bản quyền (LexisNexis) | **Bền.** Model hay bịa án lệ, còn đây là nguồn đã được kiểm chứng. | **Khó**, vì cần hợp đồng với LexisNexis hoặc Thomson Reuters. Nhưng không độc quyền: LexisNexis có sản phẩm AI riêng (Protégé) và có thể cấp phép cho bên khác. |
| Cách đánh giá chất lượng (luật sư soạn đề chấm) | **Bền.** Ai định nghĩa thế nào là "tốt" trong nghề luật không phụ thuộc vào model. | **Cần người trong ngành và thời gian.** Phải tuyển luật sư từ hãng lớn và tích luỹ bộ đề. Hãng model có thể thuê làm, nhưng không phải việc chính của họ. |
| Kênh và lòng tin (khách lớn, chứng nhận bảo mật) | **Bền.** Model mạnh hơn không làm hãng luật tin hơn. | **Khó nhất.** Lấy chứng nhận mất nhiều tháng, bán cho hãng lớn mất nhiều năm, và cần có hãng uy tín dùng trước. Hãng model đã có kênh bán cho doanh nghiệp, nhưng chưa có hãng luật nào làm "bảo chứng". *(Giả định: tôi chưa tìm thấy hãng luật lớn nào thay Harvey bằng plugin của Anthropic.)* |

**Các lớp ghép khớp với nhau:** tài liệu đi từ iManage vào Vault, chạy qua quy trình hoặc agent, đối chiếu với nguồn luật LexisNexis, được chấm bằng tiêu chuẩn do luật sư soạn, rồi xuất về Word, tất cả trong một môi trường đã được chứng nhận bảo mật. Chép rời từng lớp thì đối thủ làm được, như plugin của Anthropic đã chép phần rà soát hợp đồng. Chép cả chuỗi thì khó hơn nhiều.

### Bậc 4 · Kết luận

**Độ dày: vừa tới dày.** Phần ô chat và model riêng của Harvey là "bù model yếu" và đã bị model nền làm được. Nhưng Harvey có nhiều lớp bền ghép khớp với nhau: quy trình nghề luật, tích hợp vào kho tài liệu, nguồn luật có bản quyền, chuẩn chấm do luật sư soạn, và lòng tin của hãng lớn. Lớp bọc chưa thật sự dày, vì quy trình và tích hợp chép được trong vài tháng, còn dữ liệu thuộc về khách chứ không thuộc về Harvey.

> **Lớp bọc của Harvey vừa tới dày, vì phần hỏi đáp luật thì model nền đã làm được, nhưng quy trình nghề luật, kết nối vào kho tài liệu của hãng luật, nguồn luật có kiểm chứng từ LexisNexis và lòng tin của các hãng lớn ghép với nhau, đánh đúng vào nỗi lo sai và lộ dữ liệu của luật sư. Kết luận này sai nếu trong 12 tháng tới một hãng model (ví dụ Anthropic với plugin pháp lý) ký được hợp đồng triển khai cho toàn bộ một hãng luật lớn và tự kết nối được nguồn luật có bản quyền mà không cần Harvey.**

## §4. Dự đoán

*Mốc viết: 30/11/2026. "6–12 tháng tới" tức là khoảng từ 06/2027 đến 11/2027.*

**Dự đoán 1: Harvey sẽ bán "model riêng cho từng hãng luật".**

- **Dự đoán:** trước 11/2027, Harvey sẽ công bố ít nhất một hãng luật lớn hoặc một đội pháp chế lớn dùng model riêng: model được post-train trên dữ liệu và cách làm việc của chính hãng đó, chạy trong Harvey, và bán như một gói cao cấp.
- **Dựa trên lớp nào ở §3:** đầu tư thêm vào lớp **dữ liệu riêng của khách**, kết hợp với lớp **model nền**. Ở §3, lớp dữ liệu đang có điểm yếu là dữ liệu thuộc về khách và khách mang đi được. Nếu Harvey biến dữ liệu đó thành một model đã được huấn luyện riêng cho từng hãng, khách sẽ khó rời đi hơn nhiều so với chỉ chuyển một kho tài liệu.
- **Lập luận:**
  - Hai nước đi gần nhất ở §1 (05/2025 đa model, 06/2026 → 09/2026 model riêng) cho thấy Harvey đang đi từ "dùng model của người khác" sang "sở hữu lớp model". Đồng sáng lập Gabe Pereyra đã nói thẳng mục tiêu là giúp hãng luật xây và sở hữu model chuyên biệt của riêng mình.
  - Hướng này cũng đánh vào **nỗi lo**, lực mạnh nhất ở §2: một model riêng, chạy trong môi trường có kiểm soát, giải toả nỗi lo lộ dữ liệu tốt hơn việc gửi dữ liệu cho model của hãng khác.
- **Dự đoán sai nếu:** đến 11/2027 không có hãng luật nào được công bố dùng model riêng, hoặc Harvey lại bỏ model riêng như từng làm sau năm 2024.

**Dự đoán 2: Harvey sẽ ký thêm hợp đồng nguồn luật có bản quyền ngoài nước Mỹ, trước hết ở Nhật.**

- **Dự đoán:** trong 6–12 tháng tới, Harvey sẽ ký ít nhất một hợp đồng với một nhà xuất bản hoặc nhà cung cấp dữ liệu luật của Nhật để đưa luật và án lệ Nhật vào Harvey. Đây là cách Harvey đã làm với LexisNexis ở Mỹ và với nhà xuất bản Djøf Forlag ở Đan Mạch.
- **Dựa trên lớp nào ở §3:** đầu tư thêm vào lớp **nguồn luật có bản quyền** và lớp **kênh và lòng tin**. Đây là hai lớp mà §3 đánh giá là khó chép nhất. Harvey đầu tư vào đây thay vì cạnh tranh ở lớp ô chat, lớp đã bị model nền làm thay.
- **Lập luận:**
  - Nước đi 06/2025 ở §1 (liên minh với LexisNexis) cho thấy Harvey chọn giải nỗi lo "AI bịa án lệ" bằng nguồn luật đã được kiểm chứng.
  - Ngày 12/10/2026 Harvey công bố mở văn phòng ở Tokyo ([Harvey](https://www.harvey.ai/blog/harvey-to-open-tokyo-office)). Ở thị trường mới, hãng luật sẽ không tin một câu trả lời không dẫn được nguồn luật bản địa, nên Harvey cần có nguồn luật Nhật.
- **Dự đoán sai nếu:** Harvey vào Nhật mà chỉ dựa vào khả năng của model, không có đối tác nội dung luật bản địa nào.

## §5. AI log

Công cụ AI: Claude Code (Claude Opus 5.5).

| Việc | AI hay tôi? | Kiểm lại thế nào |
|---|---|---|
| Chọn sản phẩm (Harvey) | Tôi | Đối chiếu với 3 điều kiện ở Bước 0 |
| Tìm nguồn, tổng hợp các nước đi cho §1 | AI | Mở lại từng link; kiểm ngày đăng trên trang gốc. Bỏ mốc "Harvey Agents 05/2026" vì không tìm được trang gốc ghi đúng ngày đó |
| Chọn mốc nào là "nước đi lớn" | AI đề xuất, tôi duyệt | Bỏ các vòng gọi vốn, vì đó là sự kiện tài chính, không phải nước đi về sản phẩm |
| Viết JTBD, bảng bốn lực (§2) | AI viết nháp, tôi sửa | Ghi rõ đâu là số liệu Harvey tự công bố, đâu là review của đối thủ, đâu là giả định |
| Bóc lớp và gắn nhãn bền hay bù model yếu (§3) | AI đề xuất, tôi tự hỏi lại câu "model ngày mai" cho từng lớp | Mỗi lớp phải có link bằng chứng. Ý "chưa hãng luật lớn nào thay Harvey bằng plugin của Anthropic" được ghi là giả định |
| Kết luận độ dày và vế "sai nếu" | Tôi chốt | Kiểm vế "sai nếu" có quan sát được trong 12 tháng không |
| Dự đoán (§4) | AI đề xuất, tôi chọn | Tìm tin mới nhất trước khi viết, để chắc dự đoán chưa xảy ra. Nhờ đó phát hiện nước đi "model riêng 2026" và bổ sung vào §1, §3 |
