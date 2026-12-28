<p><a href="https://shain.prajanova.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/shain-dark.png">
    <img src="./assets/shain-light.png" alt="Shain Sethi, full stack engineer" width="100%">
  </picture>
</a></p>

I build the button, and the server that gets blamed when it breaks.

At Taabi Mobility, I work on [live fleet dashboards](https://shain.prajanova.com/#fleet) tracking 1,000+ vehicles. I started there on the React and TypeScript frontend, then took on the Node.js, Apollo GraphQL, and PostgreSQL backend too. I have been building production web apps for over three years and I am open to remote full stack roles worldwide, or relocating for the right role.

[Portfolio](https://shain.prajanova.com/) · [Resume](https://shain.prajanova.com/assets/Shain_Sethi_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/shain-sethi/) · [Email](mailto:shainsethi1000@gmail.com)

### Systems and trade-offs

<details>
<summary>Hospital platform: why I put 14 NestJS services on one AWS Fargate task</summary>

A freelance client needed a hospital platform for appointments, records, billing, wards, and video consults on a low cloud bill. To skip paying for a NAT gateway, a load balancer, and separate tasks, I ran all 14 NestJS services on one ARM64 Fargate task managed with Terraform.

The trade-off: all 14 services scale together, even if only one gets busy.

```mermaid
flowchart TD
  Browser --> APIGW["API Gateway + VPC Link"]
  APIGW --> Task["1 ARM64 Fargate task (14 NestJS services)"]
  Task --> DB["1 private Postgres (1 Prisma schema per service)"]
```

[See this system in 3D](https://shain.prajanova.com/#systems)

</details>

<details>
<summary>Data migration tool: mapping 40 mismatched tables with LangGraph and human review</summary>

The new database had 40 tables whose column names did not match the old schema. I built a FastAPI and LangGraph pipeline that proposes column matches one step at a time and can switch between OpenAI, Anthropic, and Gemini.

Nothing maps itself. Every suggestion goes to a Next.js review screen with schema diagrams, where a person compares both sides and approves each match.

[See this system in 3D](https://shain.prajanova.com/#migration)

</details>

<details>
<summary>Taabi Mobility: how we sped up the fleet dashboards and deploys</summary>

Tuning our GraphQL APIs and PostgreSQL queries cut API response times by 30%. On the frontend, code splitting, lazy loading, and smaller React bundles cut load time by 40%, and moving deploys to Docker and GitHub Actions made releases 2x faster.

I also review the team's code and mentor two junior developers.

[See the fleet section](https://shain.prajanova.com/#fleet)

</details>

### Code you can read

My Taabi and freelance repos are private, so the clearest sample of how I write code is [shainsethi.github.io](https://github.com/shainsethi/shainsethi.github.io). It is one hand-written `index.html`, plain CSS, a Three.js world with no framework or build step, and Blender Python scripts for the 3D avatar and vehicles.

Click the preview to open [the live 3D site](https://shain.prajanova.com/): you can pick me up and throw me, drive the fleet truck, or run an on-call shift restarting those 14 services before they fail.

<p><a href="https://shain.prajanova.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/portfolio-dark.gif">
    <img src="./assets/portfolio-light.gif" alt="Preview of Shain's interactive 3D portfolio showing a cursor grabbing and throwing the avatar across 14 service blocks" width="100%">
  </picture>
</a></p>

Hiring for a remote full stack role or want to talk through any of these systems? [Email me](mailto:shainsethi1000@gmail.com) or download my [resume (PDF)](https://shain.prajanova.com/assets/Shain_Sethi_Resume.pdf).
