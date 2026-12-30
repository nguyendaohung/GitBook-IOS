# Ôn phỏng vấn bằng tiếng Anh

Hãy tập trả lời tự nhiên theo ý chính và ví dụ thật thay vì thuộc một đoạn giới thiệu dài. Câu hỏi behavioral cần bối cảnh, hành động của bản thân và kết quả; câu kỹ thuật cần cơ chế, trade-off và cách kiểm chứng.

## 1. Giới thiệu bản thân và động lực

Các câu dưới đây là khung luyện nói. Điền thông tin từ CV hiện tại; không dùng số tuổi, số năm làm việc hoặc dự án cũ nếu chưa kiểm tra.

**Tell me about yourself.**

> I’m an iOS developer with [years of experience] building and maintaining native applications. I work mainly with Swift, UIKit and SwiftUI. In my recent projects, I focused on [relevant feature or responsibility]. I enjoy designing maintainable features and solving technical problems. I’m now looking for a role where I can take on more responsibility and develop my skills further.

**Have you graduated? / What is your career goal?**

> I graduated with a degree in [degree] from [university]. My short-term goal is to contribute effectively to the team and understand the product. In the longer term, I want to take ownership of more complex iOS features and improve my technical leadership.

**Why do you want to work here? What interests you about this position?**

> I’m interested in the role because [specific requirement or product]. It matches my experience in [relevant skill]. I would also like to learn more about [area related to the role].

**Why did you leave your previous job?**

> I’m looking for a new challenge and an environment where I can contribute and continue growing. I appreciate what I learned in my previous role.

## 2. Kinh nghiệm làm việc và kỹ năng

**What were your main responsibilities in your most recent role?**

> I worked with the team to clarify requirements, implement iOS features, review code, fix bugs and improve reliability. For [real feature], I was responsible for [your specific contribution]. I verified the implementation with [actual tests or evidence].

**What are your favorite development tools and programming languages?**

> I mainly use Xcode, Swift and Instruments. Swift gives me strong type safety and useful concurrency features. I use Instruments to investigate memory and performance, and Git to keep changes reviewable.

**What do you enjoy about programming? What are your strengths?**

> I enjoy breaking down a complicated problem into smaller parts and finding a reliable solution. I try to communicate clearly, keep the code maintainable and verify changes rather than making assumptions.

**What skills would you like to improve?**

> I would like to improve [real skill]. I’m working on it by [specific practice]. I measure progress by [real example].

## 3. Behavioral interview: cách kể tình huống

Dùng STAR (Situation, Task, Action, Result) với trải nghiệm thật. Situation và Task ngắn; Action nêu điều bạn trực tiếp thực hiện; Result nói kết quả có thể xác nhận.

| Question | Gợi ý nội dung trả lời |
| --- | --- |
| Tell me about a difficult task. | Describe the requirement, constraints, research, your solution and verification. |
| Do you work better independently or in a team? | Explain the kinds of tasks you handle independently and how you coordinate API/design changes with others. |
| What would you do if you disagreed with your manager? | Clarify the goal, present alternatives and evidence, discuss the trade-offs and agree on a decision. |
| How do you handle pressure? | Prioritize by impact, break work into small tasks, communicate blockers early and check quality. |
| Are you willing to work overtime or travel? | State your actual availability and boundaries; do not promise something you cannot commit to. |
| What challenges do you expect in a new job? | Learning the codebase, domain and team workflow; propose a plan to learn and ask questions. |
| What do you expect from your manager? | Clear priorities, feedback, technical guidance when needed and open communication. |
| How do you handle disagreements with a colleague? | Focus on the problem, explain trade-offs respectfully, and work toward a shared outcome. |
| Describe your daily workflow. | Clarify acceptance criteria, plan implementation, test, review, communicate risks and ship changes. |

## 4. Technical interview practice (Middle/Senior)

Try to answer in English first. For every concept, explain the mechanism, trade-off and a verified example. The detailed technical lessons contain the code and edge cases.

**How do you choose between UIKit and SwiftUI?**

> I consider the deployment target, existing codebase, UI complexity and SDK compatibility. UIKit gives explicit control over view controllers and layout. SwiftUI makes state-driven interfaces easier to compose. I can introduce SwiftUI incrementally using UIHostingController while sharing the domain and data layers.

**How do you prevent stale search results?**

> I debounce input, remove consecutive duplicates and use flatMapLatest or task cancellation so only the latest query updates the UI. I handle errors inside the request stream, and use a request identifier if cancellation cannot stop the underlying operation.

**How do you investigate a performance issue?**

> I reproduce the issue on a representative device, measure a baseline with Instruments, identify the bottleneck, apply a focused fix and measure again. I check memory, main-thread work and network timing instead of assuming the cause.

**How do you ensure data consistency?**

> I define a source of truth, use stable identifiers, isolate writes, handle errors and migrations, and test offline and concurrent changes. I avoid passing managed model instances across contexts.

**How do you handle an unfamiliar production bug?**

> I collect reproduction steps, logs and crash information, isolate the affected component, propose a small verified fix and add a regression test. I communicate the risk and monitor the result after release.

**Tell me about a challenging technical decision.**

> In [real project], we needed to [requirement]. I considered [alternatives]. I chose [solution] because [trade-off]. My contribution was [action], and I verified it by [test or observation].

## Từ vựng chuyên ngành trong câu trả lời

Giữ câu trả lời tiếng Anh nguyên vẹn để luyện nói. Khi gặp từ khóa, hãy hiểu ý nghĩa trong ngữ cảnh kỹ thuật thay vì dịch từng chữ.

| Term | Nghĩa trong phỏng vấn |
| --- | --- |
| trade-off | Sự đánh đổi giữa các mục tiêu, ví dụ performance và độ phức tạp. |
| deployment target | Phiên bản OS tối thiểu app hỗ trợ. |
| maintainability | Khả năng bảo trì, sửa đổi và kiểm thử code. |
| stale response | Phản hồi cũ không còn phù hợp với request/state hiện tại. |
| bottleneck | Thành phần giới hạn hiệu năng của toàn flow. |
| ownership / lifetime | Ai sở hữu đối tượng và thời điểm đối tượng tồn tại/được dọn. |
| race condition | Lỗi phụ thuộc thứ tự hoặc timing của công việc đồng thời. |
| regression test | Bài test ngăn một lỗi đã sửa xuất hiện trở lại. |
| acceptance criteria | Các điều kiện xác nhận task đã hoàn thành. |
| measurable result | Kết quả có thể kiểm chứng bằng số liệu hoặc quan sát. |

## 5. Thực hành

Record a 60-second introduction, a STAR story and two technical answers. Listen for clarity rather than memorizing a perfect script. If asked a follow-up you do not know, explain what you understand and how you would confirm the missing detail.

[Ôn câu hỏi kỹ thuật](question-interview.md)
