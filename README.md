<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:2EAD33&height=180&section=header&text=Dorivaldo%20Ngoma&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Engenheiro%20de%20Testes%20S%C3%A9nior%20%C2%B7%20Luanda%2C%20Angola&descSize=18&descAlignY=58&animation=fadeIn" />

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3500&pause=900&color=2EAD33&center=true&vCenter=true&width=560&lines=Qualidade+como+engenharia%2C+n%C3%A3o+como+fase;Arquitectura+de+automa%C3%A7%C3%A3o+e+QAOps;Playwright+%C2%B7+TypeScript+%C2%B7+Appium;Do+requisito+%C3%A0+evid%C3%AAncia" alt="Qualidade como engenharia, não como fase" />
</div>

### QUEM SOU

<div>
  <a href="https://www.linkedin.com/in/dorivaldongoma" target="_blank"><img src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:dorivaldongoma@gmail.com"><img src="https://img.shields.io/badge/-Gmail-%23333?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</div>

```ts
import { test } from '@src/dorivaldo-ngoma/core/fixtures/fixtures';
import { dorivaldoNgomaPrimaryData as aboutMe } from '@utils/data-set';

test.use({ profile: aboutMe.profiles.seniorTestEngineer.profile });

test.describe(
  'QUEM SOU',
  {
    tag: ['@perfil', '@qaops', '@desktop'],
    annotation: [
      {
        type: 'Funcional',
        description:
          'COMO ENGENHEIRO DE TESTES SÉNIOR ESTRUTURO A QUALIDADE COMO ENGENHARIA E NÃO COMO FASE, DO REQUISITO À EVIDÊNCIA.',
      },
    ],
  },
  () => {
    test(
      'DORIVALDO NGOMA - ENGENHEIRO DE TESTES SÉNIOR - LUANDA, ANGOLA',
      {
        tag: '@functional',
      },
      async ({ engineer, pipeline }) => {
        await test.step('DADO QUE SOU CERTIFICADO ISTQB CTAL-TAE, CTAL-TM E CTFL', async () => {
          await engineer.validateCertifications({ certifications: aboutMe.certifications });
        });
        await test.step('E ESTRUTURO A AUTOMAÇÃO POR CAMADAS, PROJECTO, CANAL, AMBIENTE, PERFIL E AUTENTICAÇÃO', async () => {
          await engineer.designAutomationArchitecture({ layers: aboutMe.architecture.layers });
        });
        await test.step('QUANDO UMA MUDANÇA CHEGA À PIPELINE', async () => {
          await pipeline.runByImpact({ change: aboutMe.pipeline.change });
        });
        await test.step('ENTÃO VALIDO A QUALIDADE DO REQUISITO À EVIDÊNCIA', async () => {
          await engineer.validateTraceability({
            from: aboutMe.traceability.requirement,
            to: aboutMe.traceability.evidence,
          });
        });
        await test.step('E PUBLICO OS RESULTADOS SEM TRABALHO MANUAL', async () => {
          await pipeline.publishResults({ targets: aboutMe.pipeline.reports });
        });
      },
    );
  },
);
```

```text
Running 1 test using 1 worker
  ✓  1 [desktop] › QUEM SOU › DORIVALDO NGOMA - ENGENHEIRO DE TESTES SÉNIOR - LUANDA, ANGOLA
  1 passed
```

### O QUE CONSTRUO

- **Arquitectura de automação** em monorepo: camadas, projectos, canais (Web, API, Mobile), ambientes, perfis e autenticação, sem copiar e colar entre projectos.
- **Um motor de automação** versionado e publicado como pacote, que separa o que é comum (execução, sessões, análise de impacto, relatórios) do que é de cada projecto.
- **QAOps**: o teste vive na pipeline, corre de noite, escolhe o que executar pelo impacto da mudança e publica os resultados sozinho.
- **Rastreabilidade** do requisito ao caso de teste, à execução e à evidência.
- **IA generativa nos testes**, com regras: valida-se, cita-se a fonte e decide quem testa.

### FERRAMENTAS ACTUAIS

<div>
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Appium-662CAB?style=for-the-badge&logo=appium&logoColor=white" />
  <img src="https://img.shields.io/badge/JMeter-D22128?style=for-the-badge&logo=apachejmeter&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white" />
</div>

<sub>São as que uso, não uma condição: o que importa é a arquitectura por trás delas.</sub>

### NESTE MOMENTO

- A preparar o **ISTQB CT-GenAI** (Testing with Generative AI).
- A mentorar quem está a entrar na área de testes.
- Fala comigo sobre arquitectura de testes, suites grandes estáveis, dados de teste e IA na qualidade de software.

<div align="center">
  <img width="49%" height="195px" src="https://github-readme-stats.vercel.app/api?username=dorivaldongoma&show_icons=true&count_private=true&hide_border=true&title_color=2EAD33&icon_color=2EAD33&text_color=c9d1d9&bg_color=0d1117" alt="Estatísticas do GitHub" />
  <img width="41%" height="165px" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dorivaldongoma&layout=compact&hide_border=true&title_color=2EAD33&text_color=c9d1d9&bg_color=0d1117" alt="Linguagens mais usadas" />
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dorivaldongoma/dorivaldongoma/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dorivaldongoma/dorivaldongoma/output/github-snake.svg" />
    <img alt="Cobrinha a comer as contribuições" src="https://raw.githubusercontent.com/dorivaldongoma/dorivaldongoma/output/github-snake.svg" />
  </picture>
</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2EAD33,100:0d1117&height=100&section=footer" />
