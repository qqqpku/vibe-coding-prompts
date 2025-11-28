给 AI 的提示词文档 (Prompt)
您可以直接复制下面的内容发送给 AI：

markdown
# Project Request: Baby Growth Log Web App

I need you to build a mobile-first web application for tracking baby growth logs.
The app should be built with React + Vite, using Vanilla CSS for styling.
It must support both local storage (IndexedDB) and cloud sync (Supabase).

## Core Features

1.  **Daily Log Form (Home Page)**:
    -   Input fields for: Time, Breastfeeding (Left/Right duration), Formula/Rice Cereal (Scoops), Sleep duration, Diaper (Pee/Poop), and Notes.
    -   **Smart Summary**: Automatically generate a text summary based on inputs (e.g., "Total Breast: 20min, Cereal: 2 scoops...").
    -   **Edit Mode**: Ability to edit existing logs. When editing, do not duplicate the auto-generated summary in the notes field.

2.  **Log History**:
    -   Display a list of all past logs, sorted by date (newest first).
    -   Each log card should show the summary and allow "Edit" or "Delete".

3.  **Data Storage (Hybrid Strategy)**:
    -   **Abstraction Layer**: Create a [storage.js](cci:7://file:///Users/charlesqi/Desktop/antigdemo/baby-log/src/services/storage.js:0:0-0:0) service that switches between Local and Cloud modes.
    -   **Local Mode**: Use IndexedDB (via `idb` library) as the default fallback.
    -   **Cloud Mode**: Use Supabase if environment variables (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`) are present.
    -   **Data Isolation**: Implement a simple password-based auth. Hash the password to generate a `user_id`. Use this `user_id` to filter data in Supabase, ensuring users only see their own data.

4.  **Data Management**:
    -   **Export**: Button to download all logs as a JSON file.
    -   **Import**: Button to upload a JSON file. *Crucial*: When importing, regenerate IDs for all records to prevent overwriting existing data (treat import as a copy operation).

5.  **UI/UX**:
    -   **Mobile-First**: Design for phone screens first. Large buttons, easy-to-tap inputs.
    -   **Clean Header**: Show only "New", "History", and a "More" dropdown menu (containing Export, Import, Logout).

## Technical Constraints
-   Use `react-router-dom` (optional, or just conditional rendering for simplicity).
-   Use `@supabase/supabase-js` for cloud interaction.
-   Prevent SQL injection by using Supabase's parameterized queries.
-   Ensure the app works offline (PWA capabilities are a plus but not required initially).

==============================================================================
逐句解析：为什么要这么写？
下面我为您解释每一部分的作用，帮您理解如何与 AI 有效沟通。

1. 项目概览 (Project Request)
"I need you to build a mobile-first web application for tracking baby growth logs." 意思：我要做一个宝宝成长记录网页应用，优先适配手机端。 作用：定基调。告诉 AI 这是给手机用的，所以按钮要大，排版要竖屏友好。

"The app should be built with React + Vite, using Vanilla CSS for styling." 意思：用 React 和 Vite 框架，样式用原生 CSS。 作用：定技术栈。防止 AI 给您用复杂的 Tailwind 或其他您不熟悉的库。

2. 核心功能 (Core Features)
"Smart Summary: Automatically generate a text summary..." 意思：智能总结：根据输入自动生成一段文字总结。 作用：这是我们之前反复调试的功能。明确告诉 AI 要自动生成，省得以后再加。

"Edit Mode: ...do not duplicate the auto-generated summary..." 意思：编辑模式：不要把自动生成的总结重复添加到备注里。 作用：防坑指令。这是我们之前遇到的那个 Bug，直接写在需求里，让 AI 一开始就避开。

3. 数据存储 (Data Storage)
"Hybrid Strategy... Abstraction Layer: Create a storage.js..." 意思：混合策略... 抽象层：创建一个 
storage.js
。 作用：架构设计。这是本项目最精华的部分。告诉 AI 把存储逻辑独立出来，这样以后切换数据库（比如从 Supabase 换成 Firebase）只需要改这一个文件，不影响界面。

"Data Isolation: Implement a simple password-based auth..." 意思：数据隔离：实现简单的密码认证... 作用：安全需求。明确指出不需要复杂的注册登录，只要一个密码就能隔离数据，既简单又安全。

4. 数据管理 (Data Management)
"Crucial: When importing, regenerate IDs..." 意思：关键：导入时，重新生成所有记录的 ID... 作用：防坑指令。这是我们刚才修复的那个严重 Bug（数据覆盖）。明确告诉 AI 导入等于复制，不是移动。

5. UI/UX (用户界面)
"Clean Header: Show only 'New', 'History', and a 'More' dropdown menu..." 意思：简洁头部：只显示"新记录"、"历史记录"和"更多"下拉菜单。 作用：界面细节。直接指定我们优化后的界面布局，省去后期的 UI 调整工作。

总结
这份文档不仅仅是"需求列表"，它实际上包含了我们在这个项目中积累的所有经验教训（Bug 修复、架构优化、安全策略）。

把这份文档给任何一个 AI，它都能生成出一个高质量、架构成熟且避开了常见坑的项目代码，起步就是我们现在的水平！

