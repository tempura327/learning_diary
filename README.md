12/6(S)

12/5(S)

12/4

12/3
- 讀 [Extend Claude with skills](https://code.claude.com/docs/en/skills) 了解 custom command
  - skill 跟 command 都是給 AI 的說明書，都可以在 GUI 上透過 `/` 呼叫。但是 command 可以避免 AI 自動使用
  - command 必須放在專案根目錄的 .claude/commands。不可以放 .agents/commands，也不可以放 monorepo 的 workspace 下的 .agents/commands。放那些位置不會被讀取到
  - command 可以拆階層，以下圖來說有`/test`、`/frontend:state`、`/frontend:component` 3 個 command
    <img width="496" height="198" alt="custom command" src="https://github.com/user-attachments/assets/efc46b7e-be6a-4718-8edf-449a6eb2c35a" />

12/2
- 閱讀[MCP Is Dead Simple. And That's Exactly the Problem](https://dev.to/sylwia-lask/mcp-is-dead-simple-and-thats-exactly-the-problem-5811)
  - MCP（Model Context Protocol）是通訊協定。它定義了一套標準 interface，讓 AI clients 能探索可用工具、讀取工具說明與所需參數，並進而呼叫這些工具
  - MCP 的優點是當多個客戶端都需要同功能時，不必為每個客戶端撰寫客製化的整合程式，只需建立一個 MCP Server 並將其公開，接著設定各個客戶端連線至該 server 即可
  - 一個 MCP server 可以有多個 MCP 工具。用 JS 或 TS 寫的 MCP server，有以下幾種方法可註冊工具給MCP sever
    1. 官方 SDK 的高階 McpServer.registerTool()。見 [code-review-agent](https://github.com/sylwia-lask/code-review-agent/blob/feat/steve-mcp-hr/hr-server/hr-server.ts#L33)
	2. 官方 SDK 的低階 Server.setRequestHandler()，自己處理 tools/list 和 	tools/call。見 [Playwright MCP server](https://github.com/microsoft/playwright/blob/6160f8f2f0c64f7c680f8dc8755ce64b3f0b80e9/packages/playwright-core/src/tools/utils/mcp/server.ts#L74)
	3. 不用 SDK，自己實作 JSON-RPC 的 tools/list 和 tools/call
  - 呼叫流程
    <img width="992" height="1172" alt="how to call mcp" src="https://github.com/user-attachments/assets/341b4286-4348-4467-ad96-4ce6467837dd" />

12/1

11/30

11/29(S)

11/28(S)
- 閱讀[Docker Compose 是什麼？為什麼許多專案都選擇使用？](https://app.notion.com/p/explainthisio/Docker-Compose-3f22d1d1de188044995cc9eed3a2f323)
  - docker compose 是 container 的設定檔，概念就像package.json的script。讓開發者只要簡單`docker compose`，而不必關注細節
   - 具體來說 compose.yaml 內定義了 docker 指令要搭配甚麼 flag、container啟動之間的相依性、前後端連接要用哪個 port 這些繁瑣但又常見的細節，除了幫開發者省去下指令麻煩，也能幫助團隊新成員迅速建立起環境
  - [awesome-compose](https://github.com/docker/awesome-compose) 內有許多 compose.yaml 可以參考
- compose.yaml 的 top-level 有幾個主要區塊。必定會有的是 services
  - services 代表 application service。不過 docker compose 的架構下，一個 service 可以拆成多個 container
  
  - networks 用於叫 Docker 建立內部網路。建立網路是為了隔離，讓每個 container 只能存取到他需要的東西，而不給予過多的權限、避免一個 contaier 被入侵後波及其他 container
    - 沒有寫的話，Docker 會自動建立叫`<專案名>_default`的網路。service 沒寫 networks 時，會接到此 default 網路

  - volumes 用於宣告這個專案有哪些 named volume，並叫 Docker 建 volume，但若已有該名稱的 volume 存在，則不新建 [🔖](https://github.com/tempura327/learning-diary/blob/master/2025/README.md#29)
    
  - secrets 用於把密碼放在檔案裡交給 container，不寫進環境變數。好處是避免被印在 log、被錯誤監測工具紀錄導致洩漏
  - 以 [react-express-mongodb](https://github.com/docker/awesome-compose/blob/master/react-express-mongodb/compose.yaml) 為例解釋
      <details>
		  <summary></summary>
          <img width="612" height="958" alt="螢幕擷取畫面 2026-11-23 174559 - 複製" src="https://github.com/user-attachments/assets/c4f65a0d-df1b-4c53-a67e-1bdc36120065" />
    </details>

11/27

11/26

11/25

11/24

11/23

11/22(S)

11/21(S)

11/20
- 閱讀[如何寫自己的 Docker 映像檔? 為什麼 Docker 要分映像層](https://app.notion.com/p/explainthisio/Docker-Docker-image-layer-3d62d1d1de18800e91b3fe0c9a06cba7)
    - Dockerfile 是 build image的模板，docker compose 則是 container 的設定檔
    - Dockerfile 內做的事通常有一定的套路
    
    ```dockerfile
    # 以SPA的前端專案為例
	# 1. FROM：選基底映像
    FROM node:26.13.1-alpine AS build
	
	# 2. WORKDIR：設定工作目錄
    WORKDIR /src
	
	# 3. COPY：先只複製依賴清單
    COPY package.json package-lock.json ./
	
	# 4. RUN：裝依賴
    RUN pnpm install --frozen-lockfile
	
	# 5. COPY：再複製其餘原始碼
	COPY src ./src

	# 6. RUN 建置指令
    RUN pnpm run build:dev

	# 7. EXPOSE：標明要開的 port。若是SPA前端就不必
	
	# 8. CMD：寫容器啟動時要跑的指令。若是SPA前端就不必
    ```

    ```dockerfile
	# 以 Python 後端專案為例（FastAPI）
	# 1. FROM：選基底映像
	FROM python:3.14-slim
	
	# 不寫 .pyc 檔；log 直接輸出，不經過緩衝
	ENV PYTHONDONTWRITEBYTECODE=1 \
	    PYTHONUNBUFFERED=1
	
	# 2. WORKDIR：設定工作目錄
	WORKDIR /app
	
	# 3. COPY：先只複製依賴清單
	COPY requirements.txt ./
	
	# 4. RUN：裝依賴
	RUN pip install --no-cache-dir -r requirements.txt
	
	# 5. COPY：再複製其餘原始碼
	COPY src ./src
	
	# 6. 建置指令：Python 不用編譯，通常沒有這步
	
	# 7. EXPOSE：標明要開的 port，不會真的打開 port
	EXPOSE 8000
	
	# 8. CMD：容器啟動時要跑的指令
	CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", 	"8000"]
    ```

    - docker 在 image 的設計上採分層的形式。image 乍看之下是一體的，但在實際存的時候，會被分成很多層
        - 由於存的時候被拆開，在下載時也就會同時下載不同層，最後 Docker 再把它們組合起來，形成容器的檔案系統
        - COPY, RUN, ADD會增加layer，FROM則是把template的layer帶進來，所以也會增加layer
    - docker build 有時候能跑很快，因為其實它有做快取。只要執行的指令沒變、執行指令的目標檔案也沒變，那就會用快取(舊的image)

11/19

11/18

11/17

11/16
- 閱讀[3-1 為團隊建置 AI 工作流](https://app.notion.com/p/explainthisio/3-1-AI-34e2d1d1de1880238bf5d9d9d71f99a5)
  - 測試驅動開發（TDD） 步驟依序為
    1. 先撰寫測試，此時因為還沒有對應的程式碼，測試不會通過
    2. 撰寫最少量的程式碼，讓所有測試得以通過。此時有基本實作，但程式碼品質可能不佳
    3. 重構
    4. 再次跑測試。重構後所有測試皆通過，才算是完成整個功能的開發

11/15(S)

11/14(S)

11/13
- 閱讀[2-4 選對的模型與工具避免 AI 代理帳單費暴漲](https://app.notion.com/p/explainthisio/2-4-AI-3402d1d1de18803caecad27366e202eb)
  - 規劃用頂規模型，執行用輕量模型
  - Amp 團隊會定期發布模型[推薦清單](https://ampcode.com/models)，可做為選擇使用模型的參考
  - 在工具同時提供 MCP 與 CLI 的情況下，普遍來說使用 CLI 的消耗的 tokens 更少
  - 使用 AI 時善用搭配工具工具
    - Caveman 可讓讓輸出更精簡，TOON 格式也可讓輸出更精簡。然而他們都是拿可讀性來換取節省 token
    - 對codebase不熟時，用[React Grab](https://www.react-grab.com/) 輔助抓 bug，速度快 3 倍，token 省 60%
    - codebase龐大時，用[Codegraph](https://github.com/colbymchenry/codegraph) 先掃過整個 repo，把函式、類別、模組、呼叫關係...等資訊抽出來，存成一個知識圖譜。可節省 35% token
- 了解 React Grab
  - AI 修改某個組件時，需要大量來回搜尋才能找到該改的 code，這很花時間與 token。人類開發者也需要在 dev tool 跟 code 之間切換才能找到
  - 必須知道如何在畫面上重現問題，才可用 React Grab 複製 context，以定位問題。不過需要注意仍有可能找到的是症狀，而非病因。如果是這種狀況，花費在探索的 token 還是無法全省下
  - `race condition`、`效能`、`快取問題造成的chunk error` 這類 UI 上看不到的問題幫不上忙

11/12

11/11

11/10

11/9

11/8(S)

11/7(S)

11/6

11/5
- 閱讀[2-3 有效縮減上下文避免 AI 代理帳單費暴漲](https://app.notion.com/p/explainthisio/2-3-AI-3402d1d1de1880f18ea5c761e0ba47a6)
  - 帳單暴漲的常見原因有 4 個，分別為「AI 輸出過於冗長」、「同個 session 內的對話太多輪」、「模糊的指示導致的探索成本」、「殺雞焉用牛刀」
  - 所有 AI 模型的輸出 token 計費，都遠高於輸入 token。因此省錢的重點是`如何在不影響產出品質的前提下，減少輸出的 token 數`
  - AI 模型是無狀態的，要讓它記得之前的事，就必須把所有歷史對話都放進輸入視窗。也就是說對話輪數越多，占用的input token 就越多。利用 `/new`、`/compact`可有效避免 input token 隨對話輪數無限膨脹
  - 指令過於模糊，AI 就需要先在整個 codebase 搜尋，才能找到要改的檔案。若已知道問題出在哪個檔案，就直接把檔案路徑附上
  - 殺雞焉用牛刀是指用高階模型去處理不須深度思考的任務，或者開了太高的 effort 去處理簡單的任務。`/effort low`可以把effort調低

11/4
- 閱讀[2-2 透過 git worktree 讓多代理平行操作](https://app.notion.com/p/explainthisio/2-2-git-worktree-3402d1d1de1880c59a52d66e81f40df7)
  - 多代理同時運作，最大的挑戰是衝突。git worktree 則是目前主流解法
  - git worktree 的概念是 把程式碼複製成多份，讓不同的分支擁有各自獨立的 HEAD。如此一來對不同分支的改動因為是同時複製多份不同的程式碼，所以就不會互相衝突
  - 只要告訴 AI 「用 git worktree 幫我開多個子代理」即可

11/3
- 閱讀[2-1 透過子代理突破單一代理的限制](https://app.notion.com/p/explainthisio/2-1-3402d1d1de1880bf83b5fa7139e96124)
  - 單一 agent 有2個先天限制，分別為輸入窗口爆炸、效率問題
    - 輸入窗口爆炸指的是 context rot，導致產出變差
    - 效率問題則是指無法同時並行處理多個任務
  - sub agent 可有效解決上述問題
    - 通常會有1個 agent 掌握全局，並將任務切分後分派 sub agents，再將各子代理的結果整合 
    - 使用`/council n=N`可開啟 N 個 sub agent，或者也可以用自然語言要求 agent 去開 sub agent

11/2

11/1(S)
- 閱讀[1-6 建立健康的 AI 驅動團隊文化](http://app.notion.com/p/explainthisio/1-6-AI-32e2d1d1de188018b371f95097b66ae0)

10/31(S)

10/30

10/29
- 閱讀[1-5 為團隊建立複利工程 (compound engineering) 的基礎](https://app.notion.com/p/explainthisio/1-5-compound-engineering-32e2d1d1de188039b2d3ffc99f46ef03)
  - 由於 AI 沒有長記憶，所以 session 關掉後，提醒過的事他就忘了。而複利工程(Compound Engineering)就是為了處理這個問題
  - 複利工程做的是「是當 AI 執行指令並出現問題時，不只是請它當下修正，同時要把修正過程中積累的經驗、犯過的錯誤，寫入某個規則或指南」
- 了解複利工程具體作法
  - 在專案放[Capture Skill](https://gist.github.com/jediahkatz/e528631580cc42dd5b8092aa7f162851)後，等 AI 修正完再多跟它多說一句「把這次的內容整理成 skill(capture this as a skil)」
    - capture skill 可協助保存專業判斷，但團隊必須保有人類的專業把關機制。若不控管就讓不理解技術選擇的成本、效益的人去做 skill，可能產出不合專案使用的 skill，甚至到後期 skill 之間互相衝突，導致 AI 的產出品質越來越差
  - 先安裝 [Claude Code APP](https://github.com/apps/claude) [到 GitHub](https://support.claude.com/en/articles/10167454-use-the-github-integration)。並在[workflow 內使用 anthropics/claude-code-action](https://github.com/anthropics/claude-code/blob/58d6da1e34d6cd1c6379dcbf568bd66f5f9b6102/.github/workflows/claude.yml#L6)。做 code review 時，若發現某個要點應該被整理進既有的文件或代理技能，就直接 @Claude Code 在 code review 當下完成新增

10/28
- 閱讀[1-4 如何打造讓 AI 代理更有效運作的程式碼庫?](https://app.notion.com/p/explainthisio/1-4-AI-32e2d1d1de1880138a8ad2162fd30b45)
  - 利用 linter、formatter、test、husky 驗證產出的code。選擇[速度較快的工具](https://cpojer.net/posts/fastest-frontend-tooling)有助於縮短 AI 驗證的時間
    - 利用 git hook 搭配上述工具更能有效強迫 AI 遵守規範
  - 文件可直接放在 repo 內，方便 AI 直接查看

10/27

10/26

10/25(S)

10/24(S)

10/23

10/22

10/21

10/20

10/19

10/18(S)

10/17(S)

10/16

10/15

10/14

10/13

10/12

10/11(S)

10/10(S)

10/9

10/8

10/7

10/6

10/5

10/4(S)
- 閱讀[1-3 檔案系統 (filesyetem) 對 AI 代理為什麼重要?](https://app.notion.com/p/explainthisio/1-3-filesyetem-AI-32e2d1d1de1880b5b2e0e5b3c827ef53)
  - 代理搜尋(agentic search)，是將整個程式碼庫視為一個檔案系統。agent 會直接使用 ls、find、grep、cat 等 bash 指令，在整個程式碼庫中搜尋最相關的內容，再將搜尋到的結果放入模型的輸入窗口中
  - 讓程式碼庫對 AI 更友善的三個核心實踐 
    - [The Vertical Codebase](https://tkdodo.eu/blog/the-vertical-codebase) 提出以模組來做檔案排放哪個資料夾的依據，而不是依照 components、hooks、stores 來排放。這個概念就是 co-location [🔖](https://github.com/tempura327/learning_diary/2026/README.md#922)
    - 命名足夠清晰且語義明確(e.g. userData 會比 data 來得明確)
    - 保持命名一致，並整理通用語言(e.g. 當提到機車，一律使用 scooter，而不是 scooter和 motorcycle 都使用)

10/3(S)

10/2
- 閱讀[1-2 透過代理技能 (Agent Skills) 讓 AI 的產出更可控 ](https://app.notion.com/p/explainthisio/1-2-Agent-Skills-AI-32e2d1d1de18803c8c06de1117191908)
  - 如果過去沒有整理代理技能的經驗，可以參考 skills.sh 這個網站，它是一個開源的代理技能生態系，上面有各種主題的代理技能可以參考。或者也可以參考 [anthropic/skills](https://github.com/anthropics/skills)

10/1
- 閱讀[1-1 為什麼你的 AI 代理總是越做越笨? 如何解決這問題?](https://app.notion.com/p/explainthisio/1-1-AI-32e2d1d1de1881a09964c280f2232174)
  - **上下文窗口(context window)** 是 AI 能同時處理與記憶的最大資料量，相當其**短期工作記憶**
    - 佔用太多 context window 的 token，會導致上下文腐敗(context rot)，這就是輸出品質下降的原因
    - AI 已知的通用知識，不需要再重複解釋。重複解釋會浪費 token
    - 不同的任務，不應該混在同一個 context window，應該要`/new`開新的
    - 使用`/status`主動檢查 context window 佔用比例，達到70~80%時，可用`/compact`壓縮 context，讓 AI 總結談話內容，然後再開新的 context window 繼續
  - AGENTS.md 和 CLAUDE.md 是給 AI 看的 README.md
    - 每個專案最多只會各有一個
    - 雖然它們很有用，但不建議把所有規範都放進去。只有那些每次 AI 代理運作時都必然會用到，且永遠不可違反的規則，才適合放在裡面。通常裡面會寫 repo 的架構、convention、
    - 在其加入指示，以要求 AI 精簡輸出。要求 AI 在 plan mode 時盡可能精簡輸出，甚至在不影響理解的前提下捨棄部分語法規範。這樣可以有效降低每次互動在 context window 中佔用的 token
  - [SKILL.md](https://agentskills.io/home) 是給 AI 看的詳細步驟、參考的資料說明書
    - 一個極完整的 skill 由 SKILL.md、script、reference、assets 組成
    - SKILL.md 由 metadata (name、description)、instruction 組成，instruction 用於告訴agent每個步驟做啥、做到哪裡記得停下來檢查甚麼、寫code時候的best practice、參考資料
    - 一開始只會載入 metadata，之後 AI 會根據 description 判斷是否載入 skill 的其他部分，因此可以節省占用 context window 的 token
  - 「如果刪掉所有 skill，這條規則(對這個專案)還應該存在嗎？」 如果是，那條規則應該放在 AGENT.md，而不是SKILL.md。因此說「真理放AGENT.md，依照狀況不同的放SKILL.md」

9/30

9/29

9/28

9/27

9/26
- 閱讀[為什麼在 AI 代理時代，越來越多設計系統選擇 StyleX](https://app.notion.com/p/explainthisio/AI-StyleX-3de2d1d1de188070a987e3f00193c72a)
  - 對 AI 來說閱讀 StyleX 跟 Tailwind 的 code 所需時間幾乎無異
  - StyleX 有 type-safe 的功能，可避免 AI 產生幻覺
    - 如果使用 Tailwind 的話，雖然原生沒有驗證 class 的功能，但還是可以利用 [eslint-plugin-tailwindcss](https://github.com/francoismassart/eslint-plugin-tailwindcss) 做檢查，以避免幻覺
    - 以上兩點搭配起來 StyleX 會更適合極大量導入 AI 的團隊。反之則還是 Tailwind 的開發體驗對人類會比較好
9/25

9/24

9/23

9/22
- 閱讀[淺談 Atomic CSS 的發展背景與 Tailwind CSS](https://blog.huli.tw/2022/05/23/atomic-css-and-tailwind-css/)
  - atomic CSS 要解決的是「一旦 CSS 規則跟 context 有關(e.g. .media .imgExt, .media .img)，在大型專案中維護就會變得困難」的問題
  - 優點
    - class name 變得與 context 無關，scope 也變小，因此更好維護也更好改動
    - CSS 大小是線性成長的，重複的規則都會用到同一個 class name，因此檔案大小大幅降低
    - 容易可以支援 LTR 跟 RTL 的文字排列方式
- 閱讀[StyleX 是什麼? 解決了什麼問題? 適用在什麼場景?](https://www.explainthis.io/zh-hant/swe/stylex-intro)
  - [StyleX](https://stylexjs.com/docs/learn/thinking-in-stylex) 是 CSS library。跟 styled-component 一樣屬於 CSS in JS，但是效能更好。
  - styleX 解決就近管理(co-location)、套用樣式分辨難易度(deterministic resolution) 的問題
  - 優點
    - 讓 style 放在組件旁邊 (co-location)，以方便管理
        ```jsx
            import * as stylex from '@stylexjs/stylex';

            <!-- MyComponent 的 style 就放在它旁邊 -->
            const styles = stylex.create({
              foo: {
                color: 'red',
                backgroundColor: 'blue',
              },
              bar: {
                padding: '4px 8px',
                margin: '4px'
              },
            });

            function MyComponent({ style }) {
              return <div {...stylex.props(styles.foo, styles.bar, style)} />;
            }
        ```
    
    - 解決當有多個同屬性的class name套用於一個元素時，無法一眼看出哪個 style 會被套用的問題 (deterministic resolution)
        ```html
        <!-- blue放在red後面不代表文字真的會是藍色 -->
        <!-- 必須去讀css檔，看哪個 class 優先序比較高，才能知道 -->
        <span class="red blue">title<span>
        ```
    - 透過 styleX API 建立的樣式會被編譯成 atomic CSS，故能重複使用這些class
        前項編譯結果
        ```css
        .x1e2nbdu {
            color: red;
        }
        .x1t391ir {
            background-color: blue;
        }
        .x139fjs {
            padding: 4px 8px;
        }
        .x1q9fjk {
            margin: 4px;
        }
        ```

    - 自動去重
        假設建立兩個都是控制文字變紅色的樣式，最後只會編譯出一個class [🖌](https://stylexjs.com/playground?input=N4IgggDhB0AuDOAPEAuEBLAthA9gJ1gAIAqQgQ3kPlgE8AbAU0UIDM8dNCAdEAAWvpMAVvAD0Axoh4BuLgDssuAoQAyOAOY5W7Tj2ii1mmfMX4iwQgGMcdfJQC%2B2jtxD7YOANYM58aBKbGcvKixMTyJIQA6gx01pgMhO6JABYJAMq0jAAahBB0ZDTq7ACucgAmAIThYXIRAKJl6ESwqVY4ZQlk5VQMCf6UxRBlZLAJ6D6wXbB0NNDVhHWIEAx4WN5EAO5NyYme3pRdZSkM8QPw4%2Bq7Xj5%2BmUxwvvNpyWR4CS0JAKoASiq7bXR8gAjfAjBL4HrdJhkbCMShJHAfPCPWrEUTycKELHYnFtCZUO7wACMhAAvATBIhoJY3mCABTATG45msHA4FCERm1Fk86y2PAcgDkbzKgoANEyedj7JKefYAJSyILcqWsUqWWDoHC1ACyNAAwhxcHJ1kS6fLObKpW9YMU8LUADyNABunOg7v8VIg7Ag8Dp-SJ0BYbPl9gAfHrDdhtaaHaIXWGlaqsTLlcm8dQKXCAExkrP3GkMelc9NY4Psy0q0t8-BCkXiq1yxu4hVK5s4ljqzXawiRo0xuSwbPmyulwg2u2Ol1uj13L0%2Bv39bNBkPhvvRk2D7NxhNJ5Op%2BRMJREDosMjFOhETtyDVa2qQCAjkvjhi2%2B2EOmSp3oZ1hq0O9djVNUQ-yrLEAINftNyHECv3jH9QKxRV5FTEAxRAdxrl8T0HlQDBo2UUgKHzZg2GcHh%2BDnERxDnQJDyWMwMyIGtkTzHDT3GBhDQmP1nyBdQOR4Oh0HUZJYAAWmGPAPDpABiFgAHZFMUsVCFkolsw0jT5R4CVuVGRBYEEkBhNEiSpJk2SAAYbNU%2BSWBYHS0MxSxXjKAAhASXFMsTJNeSyHMClg7KJIFQqJRzdJctz3PwDoBW8kTfIsuk8HUIE6Sswgsqy0RCCJAAWABSeVVLSjLswAVkqwgqpqurCDywqSqcvSsU1aYGGMnzzP8ulkngOg6WzAA2EbVMqgAOIrVJGwNptKwgBqG0aFNUybivWokWqi7l4GKIEOsYbqkt66TUvSzLsuuvKRsqkqysuhrnuqxrCAUqyduc7lhOoE6zL887yqunK3oUkaHvHJ7Xpemq8sm7MvrawggWKWB3DkAAVJgjMSgGUvs4K1JsqzWsxVH0e1AAFVZMFeGh-uSvrluGsaJum2b5shlnsw%2B1SFMR-mFKR8m0YxtIGGscp6cZs6ZJ57Ns1m4X2e5wbhsV9aVfehaybkVt5DQkBDBwB5kDQUxCPIShviLDUnF0EBaQ1QJLaIIjKE9B2XEoylqM9OiTQY5RT3PS81RvbtahNhl80IewOQsfwAH4ORwjJBCyDO4Xji1nylzN0COckhI0HBxJBOgykDrEJ3fT8qwdeBnXUK1gHdW5KWgb0cF9f1CWgdhEVU-xQytZ10AYDZYsQUkeFBkaCoKwgCoAZkqngrXYRg5-w1uQCtV50DIcTgRiXfs4YLJN6rRDcSdBgWHgO-mQdYSTVeABxPAyEadZ20IEXUkwAAAGAASYARd7DiTICA1MqpEBEl3gVKy0BJrVSKjfBB2Zd4KQKtAIkq9tpYKlDQJBPAiHQAUkSAAnJgg%2BYFcQ0BwTwSqNC0E0NXvQ5sL8WRN3cBAQgOAHLwFfLvT6PACS90NPyXesk6iVQAGI0MUYoyR1Be4AHkIBkEsE0Gg4jJGwUYTifhvchEiLETwIkNl6FSIgDI-Acjqr6gKnUVeRjeGmNEO-IseBv6-0noOLx2I36cS-j-P%2Bg4AFANARAqBFc4EAMQcg5cWluEmOxIgFhIA7rQFXrzDJqoyG70qiNaAVkFLTRITyZhu9V7sNXhtIpLIQmmI0YI4RT8rEgAkSAexji8ByMUfqAAIko0Z6iBHaN0fowx-TjGqjMZ0yxsBd42L6QMmwTieCyX1Io7Mk1RkFU8c2OMviImBPWCEncj9n7-h0S0ZsZRd46mzDQyaBCrIkkVgpfJY1LDLgaSSSq0ARr5VXhUhStU-mTQaflUFo1l6r0he8yq4lCH5JhmkgqGLykFUmpNGFaD0HiSXtAFB0KRrLg%2BfqIk1V8nwqXoGQ5VK-kjSqSvEaqD3lEsxTQ8FKDQUouhZ86huYGnsIUqvFeFSpqEAacuJe10mmQoKhyywgZCoyuXFZeVy47oyvwQUwV0BKoyvKZNKyBU6BgoUuwwlq9LAEPpQQgq7DswFOgLyrFFKCW2oFvgmhgYFKVSDaNKh6DoA0PJZNV1Ar5rqujfatB4No0CujVZcFgZvmQs4XyiplCCVmsVtGuF%2BU5V-MqlZSF5qao5sORWqycKS3lLDZNSwY0sXgu5VC3MhDlxhvBZ881y9FZKqJCNcSwaKnKsxWUqdrqFKhoVbW81ZL8E2WhWw6N1LxIbTBTQhSAAtTAq98EfVXhimhqCs1EksAVXV5qFXlMKjVR9cqZU0OXJ6mVNizWVPygLfJuKJ0KXEqCyaNCMWQqzVO95FLV6LtBdKqd68KUjSJdmfBcLcWYcLeCqqFKiQYpsvkyapH8lZpgwa9e4lsyoLDeBokI7qriXQ4QijtD8m0PEtS6NLGMU4boBitB3HV41ssOJKjm7KokbBVZdhNjcUCfwfShSInE35MOaJ9BxrH3Sc4ZCoky76OBhve%2Bxlk1nTSetbaglV6CHgwfXmxd5Tvk1TjVQokJGTPepofWyp3r16EFBYQgqx6am4hYOgQEwCQF2iGrJeJZRoFkHlEkzJsAf4%2BGDHgTAu9stdEGvSXmRLbOVWzE5K0iz76POSM815EnQVZv7earFnbyljRoflIj1DoUfVTdC2hkK8FGs%2BRy2qBVAwopI3yv5hUKO82jfVT5ND1vsbbQU1dCmluBjDflfbmG%2BOvqaaFtBzbSPueo5B6VInQVHvg2apegLb0osIPiteH3a3DZw8Ov51rcyfOmwNgHpLNIEJ7X84NuKfPLntRR9hZTQNlO85VfUDHEUseJXdYbDG-VcfmppULkLqXDeFYVKT%2BLJ21QU%2BijSFSSSvrunitBit8qMdDbauT6Lns9ZzSi0Tzb8FyfA2a89TamlC7DZYP5BV11y-BgighXHIVEJ%2BcZteGKHtHo%2B6gx94H8dNP7YvSHjmNJTd1T5-KSaOU0MiwwnkMW4ugMS3JFL0CgQZfgSyIruX8AFZ4H7kroxhqcoq1VqLWJaumPq41ngOpbM08OaCzD1n2OoOpZVSwnyrLE9T1VfK5TFbL3-Sx3M2GwUkkxRykknymk1TVfz0FS9cyIpCxDkzbfgs1Qe6vaFWUfOzt8xSthyuiHZjJfkld%2BDeYkZpSZj7FLqP4qzUvlBi79cjR61ZKfk7mPkfEuyq9anYeoIafRqhT3wZzaodhvjVD5cYthdBofAXYf1-PZRhjFGJMgYxWtgUptozobq%2BgLPqKNoRjWtPtGuzrQi3mtnAZNOUpwgpJYLvkPtaiSLPkevRrepVr1hwvRgDjKiOjGg-h8vlOwmNJPv%2BgVNCiit6tapRvQTbhUtStdIchSj1nmmPmvN6nyvNKGs6FwRpNnqzpNHgt-pdn-hyshjxpPtNsvvThTpPqCpViSLvuwkeqXk5rQWruCrWpOuxuRvVCBlei1pyi3gZpYUSh6rrllGru9vtv3kvnJrKnNIQEjjKrBgLAqhUuzsDiNBamCpNpOk5tXqgvmnQGXpVNupGvep6itnyrWo%2Bgqn3tClwWGhKhkSvDVIPiGtQlPp4RDmvFepigjFhmtqSh6rQu9GapVmZuwYIdpr-uoawUPgUhRiOmkRga%2BuqoZj5vRsuHGpPvDl-l1hyrpp6trnKmoSrlekRuppRpUvbjqOtmWqXqGuwavHQO1mvBRpVmaiIdQZIckPLhhjQiIQXpVMkGSi3gpM6INuqjQugUXqPkSpathlNmCpIbVPrpkfgphsNjys2pwVEdBmqq4V6ueuUefhpCIW2tSlJv%2BqgUvoVPBiMYvF4d6rxuhpyrUa-rBuzrvkkeguipClapPl6vToGBvpfkUT%2Bt%2BlPjGtBjhuBuUgLEflQnRoUZfsgbiqimxl1oVFPvLuUSyvTgQh8sUbyVQrgZiuquUfKaARShtDZsEVQrcfRpVDZiMYQsejqEQkCX4fSj%2BrcV6jWkSCoNhkGhtC%2Bh6gjHcZQtQjQnQMWjesxtajsRBjcRigzkeskDCWvHQE0lqYQF5oppVAAF5GlhpqnLzLreY0LJBcEHEiEsYCF3FplNKxmVbqHJ4RpZ4AASj6%2BCj62YzqAs-Oo2veVmPxaeEKbORKXqcapB3BEZBChe3G4phBLGDBIx-OaSfxmZK6jh7mNhaC72cmqai6VaIhsKhCUmYqdZcK5RcucBpJ7mNODO6KZBY6ZqABdqEqWpGewWyKp5rquG2U9GE2AxqKCM7GwOUuDqS8068pk%2BSJ65YK5Rwq0GSRPO9G%2BKpKkGyB-pFSnC%2B6bO-5eaQBnyCMkJI69KN5EOkhNUr6MpDSoR-a%2B5EGBh8AaZ-5jGrBxahy8%2BxFaB3GWaMqjhs%2B1CS%2BY00KFxWe-xh2WK9aThWxhaEqWqlBfmNabetaMazoQlEWmApGAJz%2BhaRIyQwG564hPJ4F68uKam9KeBXyZ%2BBCcRQF3q6KE5JG-Ri6amY075mk-5xqoaplvG-6P%2BN5mZZSDBUKixthOJZlD%2B7hhllGoa9aOGAqGK4xY6xelUDuzYzudAu8lgdobwg4gyUejUvCcYzc6gd8yE%2BsGIN42omY-QbEc41ItIoez4Q8uMz4WILEssgMlkPmRIdkLAlUtVtVesKYekBscgIA9gQAA)
        ```jsx
            import * as stylex from '@stylexjs/stylex';

            const styles1 = stylex.create({
              foo: {
                color: 'red',
              }
            });

            function MyComponent1({ style }) {
              return <div {...stylex.props(styles1.foo, style)} />;
            }

            const styles2 = stylex.create({
              foo: {
                color: 'red',
              }
            });

            function MyComponent2({ style }) {
              return <div {...stylex.props(styles2.foo, style)} />;
            }
        ```

        編譯結果
        ```css
        .x1e2nbdu {
            color: red;
        }
        ```


    - type-safe API，可限制組件的 props 只接受控制某些樣式的屬性 (e.g. 只接受color、background-color)，或者限制 spacing 必須為某些數字

9/21

9/20

9/19

9/18

9/17

9/16

9/15

9/14

9/13

9/12

9/11

9/10

9/9

9/8

9/7

9/6

9/5

9/4

9/3

9/2
- 了解 vanilla CSS 造成的問題
  - 最初，控制樣式的方式只有 vanilla CSS。它的樣式是全域的，所以有全域污染的問題，而全域汙染又會衍生樣式覆蓋的問題
  - 於是後來出現了 BEM 這類使用命名結構化的方式，避免命名衝突導致的樣式覆蓋。然而，這仍然仰賴開發者遵循規則，並沒有從根本解決全域污染的問題
  - 再後來 React 誕生後，為了讓 CSS 具有獨立的 scope，所以又出現了 CSS module
  - 再後來 React 圈又出現了 CSS in JS。也是讓 CSS 具有獨立的 scope
  - 再後來又出現了 Atomic CSS。以一系列不重複的 utility class 避免命名衝突導致的樣式覆蓋

9/1
- 練習Leetcode 704. Binary Search [🖌️](https://www.typescriptlang.org/play/?#code/GYVwdgxgLglg9mABAZwKYEMBOEAWAKMEAW2QC5FCiAjVTAbQF0AaRKLAc1SnMpswEoexPogDeAKERTEAGy6zUwKIgC8iAAwBuSdLnLMMdjmVrKyAHRyw7KDkQBaRAEZtOqQHccMOYjxyliAA8agZGUPxibtJSEAjIykQwACZJPmr+ygDUiACy6LbmwDJwcJh4eKHGDgpKEQD0iABM-K7R0TDAvmZ0iSlyDKoqamyYnOGRbZOImFwgmEi9qajaU4gAvuJR7Z0ExMg9yUsDgawcXBESq9EZqoiLPtkuW9JriKgyaBNXUpUmd4c+RxPVYbaIbKIzKBzJD2J5rVyxMDIOBySxwdh4NBYXB4OiwpjqJgAZiYAFYmABOJhORrMCn8fjiRHI1HFDFY7D4PFOAnEsmU5jNRnMlGoNHsjCc3E8xrE5hOBmbIA)
  ```js
  function search(nums: number[], target: number): number {
      let left = 0;
      let right = nums.length - 1;
  
      while (left <= right) {
        const middle = left + Math.floor((right - left) / 2);
  
        if (nums[middle] === target) {
            return middle;
        }

        if (nums[middle] < target) {
            left = middle + 1;
        } else {
            right = middle - 1;
        }
      }
  
      return -1;
  };
  ```
