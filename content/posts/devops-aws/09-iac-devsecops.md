---
title: "9. IaC 與 DevSecOps"
date: 2026-12-27
tags:
  - 方法/devops
  - 方法/iac
  - 方法/devsecops
  - 工具/trivy
description: 用 CloudFormation 寫 IaC、設定檔的變更與補救、DevSecOps 各階段檢查，以及用 Trivy 檢查 Image。
draft: false
---

[[iac|IaC]] 用設定檔建立雲端環境，[[devsecops|DevSecOps]] 在流程的每一步加入安全檢查。

## IaC（Infrastructure as Code）

把主機、網路和權限寫成檔案，就能重建一樣的環境，也能一次刪除。你只描述想要的結果，工具會安排建立順序。

1. 寫設定檔，放進 [[git|Git]] 管理。
2. [[cloudformation|CloudFormation]] 讀取設定檔，呼叫 AWS。
3. AWS 建立網路、伺服器、儲存和權限。
4. 環境完成後，再佈署應用。

![Diagram: 設定檔交給 CloudFormation，自動建立環境 (IaC 與 CloudFormation 流程)](../../attachments/devops-aws/chart-882081b008821717.png)

> [!note]- 圖的文字說明
> + 設定檔（Infrastructure as Code）
>   + Parameter · 可變的設定值
>   + Resource · 要建立什麼
>   + Output · 完成後的結果
> + CloudFormation · 讀設定檔，呼叫 AWS
> + 自動建立 AWS 資源 · 網路、伺服器、儲存、權限
> + 佈署應用
> + 設定檔（Infrastructure as Code） → CloudFormation
> + CloudFormation → 自動建立 AWS 資源
> + 自動建立 AWS 資源 → 佈署應用

| 區塊 | 用途 | 必填 |
| --- | --- | --- |
| Parameters | 可變的設定值，例如主機規格 | 否 |
| Resources | 要建立的資源 | 是 |
| Outputs | 完成後的結果，例如主機 IP | 否 |

```yaml
Parameters:
  InstanceType:
    Type: String
    Default: t3.micro
Resources:
  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !Ref InstanceType
      ImageId: ami-xxxxxxxx   # 換成實際的 AMI
Outputs:
  ServerIP:
    Value: !GetAtt WebServer.PublicIp
```

- **刪除 Stack 會連資源一起刪**：Stack 是 CloudFormation 建立的一組資源。資料庫要先備份，或設定保留。
- **不要再手動改資源**：實際狀態會和設定檔不一致，這叫 Drift。
- **Terraform**：另一個常見的 IaC 工具，可以跨不同雲端使用。

## 設定檔的變更與補救

![Diagram: 設定檔寫好後，還要管變更、權限和補救 (IaC 設定檔的管理主題)](../../attachments/devops-aws/chart-18f353b75f364280.png)

> [!note]- 圖的文字說明
> + 設定檔的內容架構
>   + Parameter · 可變的設定值
>   + Resource · 要建立什麼
>   + Output · 完成後的結果
> + 變更的正常程序 · 改設定檔，不手動改資源
> + 權限配置與驗證 · 誰能改、改得對不對
> + 亡羊補牢 · 現有系統還原
> + 設定檔的內容架構 → 變更的正常程序
> + 變更的正常程序 → 權限配置與驗證
> + 權限配置與驗證 → 亡羊補牢

白板的箭頭比較像課程主題的順序；實務上，權限和驗證要在執行變更之前完成。

1. 修改設定檔，放進 Git 並發 [[pull-request|PR]] 審查。
2. 用 `aws cloudformation validate-template` 檢查語法，也可以用 `cfn-lint` 檢查得更仔細。
3. 建立 Change Set，確認會新增、修改或刪除哪些資源。看到 `Replacement: True`，代表資源會被刪掉重建。
4. 確認後才執行；更新失敗時，預設會退回原狀。

手動建立的舊系統，可以用 IaC generator 產生設定檔，再用 Resource import 納入管理。Drift detection 可找出實際狀態和設定檔的差異。

## DevSecOps

| 階段 | 檢查什麼 |
| --- | --- |
| 寫程式 | 程式裡有沒有密碼或金鑰 |
| 封裝 | 套件和 Image 有沒有已知漏洞 |
| 建立環境 | 設定檔有沒有把 port 或權限開得太大 |
| 上線後 | 有沒有異常流量或操作 |

![Diagram: 封裝、儲存、佈署的每一步都檢查安全 (DevSecOps 佈署流程)](../../attachments/devops-aws/chart-747b1fad9088f80c.png)

> [!note]- 圖的文字說明
> + DevSecOps：檢驗鏈上的安全性
>   + 自動化封裝、測試
>   + 成品儲存
>   + 佈署
> + GitHub Pages
> + 虛擬機
> + 監控 · 軟硬體、資源、行為
> + 自動化封裝、測試 → 成品儲存
> + 成品儲存 → 佈署
> + 佈署 → GitHub Pages
> + 佈署 → 虛擬機
> + 虛擬機 → 監控

## Trivy：上線前檢查 Image

[[trivy|Trivy]] 在 Image 存進倉庫之前做靜態掃描：不執行程式，只比對檔案、套件和已知漏洞。

![Diagram: 先找出 Image 的問題，再依等級決定修不修 (用 Trivy 檢查 Image 的流程)](../../attachments/devops-aws/chart-98918f837176446d.png)

> [!note]- 圖的文字說明
> + 源碼的套件庫 · package.json
> + 底層引用的 Image · 舊版的底層 Linux
> + Dockerfile · 用 root、沒做健檢
> + Image
> + Trivy · 做靜態掃描
> + 資料庫 · AVD 網站可查
> + 很多問題
> + 分等級 · CRITICAL 到 LOW
> + 優先修正 · 高等級、有修補版本
> + 暫不檢測 · 有理由才忽略
> + 底層引用的 Image → Dockerfile
> + 源碼的套件庫 → Image
> + Dockerfile → Image
> + Image → Trivy
> + 資料庫 → Trivy
> + Trivy → 很多問題
> + 很多問題 → 分等級
> + 分等級 → 優先修正
> + 分等級 → 暫不檢測

藍底方塊是白板橘字標出的重點；「優先修正」是補充的步驟，白板只寫到「分等級」。

| 問題來源 | 例子 | 怎麼修 |
| --- | --- | --- |
| 源碼的套件庫 | `package.json` 的套件有漏洞 | 升級套件，重新打包 |
| 底層引用的 Image | `FROM` 用了舊版 Linux | 換成較新或較精簡的版本 |
| Dockerfile 寫法 | 用 root 執行（HIGH）、沒做健檢（LOW） | 加上 `USER` 和 `HEALTHCHECK` |

```bash
# 只看高等級、已有修補版本的漏洞
trivy image --severity HIGH,CRITICAL --ignore-unfixed 你的image

# 檢查 Dockerfile 寫法，要另外執行
trivy config ./Dockerfile
```

暫時不修的項目寫進 `.trivyignore`，並註明原因和到期日。編號要照掃描結果複製，不同版本的寫法可能不同：

```text
# 測試環境暫時需要 root，到期後重新檢查
DS-0002 exp:2027-01-31
```

- **暫不檢測不等於修好**：只是不再顯示。用 root 執行屬於 HIGH，正式環境應該直接修掉。
- **避開有問題的版本**：Trivy 在 2026 年 3 月遭到供應鏈攻擊，受影響的有 v0.69.4、Docker Hub 的 v0.69.5 和 v0.69.6，以及 `trivy-action` 0.0.1 到 0.34.2 的大多數標籤（[官方公告](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)）。
- **[[github-actions|GitHub Actions]] 用完整的 commit SHA 指定版本**，不要只寫標籤。

白板的延伸問題是：其他工具和三大雲有沒有類似方案？其他靜態掃描工具有 Grype、Docker Scout、Snyk 和 Clair；開源的動態偵測工具有 Falco。

| 雲端 | 掃描 Image（靜態） | 執行中偵測（動態） |
| --- | --- | --- |
| AWS | [ECR 掃描、Amazon Inspector](https://docs.aws.amazon.com/inspector/latest/user/scanning-ecr.html) | GuardDuty Runtime Monitoring |
| Google Cloud | [Artifact Analysis](https://docs.cloud.google.com/artifact-registry/docs/analysis) | Security Command Center 的威脅偵測 |
| Azure | [Defender for Containers](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-containers-introduction) | Defender for Containers |
