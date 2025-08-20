# 🚀 Desafio DIO: Máquinas Virtuais no Microsoft Azure

Este repositório documenta minha experiência prática durante o laboratório de **Máquinas Virtuais no Azure**, parte da trilha de aprendizado da DIO. O objetivo foi aplicar os conceitos aprendidos, criar uma VM funcional e registrar todo o processo de forma clara, técnica e visualmente estruturada.

---

## 🎯 Objetivos do Lab

- Criar e configurar uma máquina virtual no Portal do Azure  
- Compreender os principais parâmetros de provisionamento  
- Testar conectividade e acesso remoto (RDP ou SSH)  
- Aplicar boas práticas de segurança e gerenciamento  
- Documentar o processo usando GitHub e Markdown  

---

## 🛠️ Etapas Realizadas

### 1. Criação da Conta Azure  
Utilizei o plano gratuito do [Azure for Students](https://azure.microsoft.com/pt-br/free/students/) para iniciar o laboratório sem custos.

---

### 2. Provisionamento da Máquina Virtual

- **Sistema Operacional**: Windows Server 2022  
- **Região**: Brazil South  
- **Tamanho**: B2s (burstable, ideal para testes)  
- **Grupo de Recursos**: `lab-vm-grupo`  
- **Rede Virtual/Sub-rede**: configuradas automaticamente  

![Configuração inicial da VM](./images/vm-criacao-passo1.png)

---

### 3. Configuração Detalhada

Ajustei parâmetros avançados como discos, rede, monitoramento, segurança e disponibilidade.

![Configuração avançada da VM](./images/vm-criacao-passo2.png)

---

### 4. Implantação da VM

Após revisar as configurações, a máquina virtual foi criada com sucesso.

![Implantação concluída](./images/vm-deploy-sucesso.png)

---

### 5. Configuração de Acesso

- Criação de usuário administrador: `azureuser`  
- Liberação da porta RDP (3389) para acesso remoto  
- Teste de conexão via cliente de Área de Trabalho Remota

![Interface de conexão RDP](./images/vm-conexao-rdp.png)  
![Prompt de credenciais](./images/vm-credenciais-rdp.png)  
![Área de trabalho da VM](./images/vm-desktop-conectado.png)

---

### 6. Monitoramento e Gerenciamento

- Ativei o [Azure Monitor](https://learn.microsoft.com/pt-br/azure/azure-monitor/overview) para acompanhar uso de CPU e memória  
- Configurei alertas básicos para consumo elevado  
- Visualizei insights no grupo de recursos

![Monitoramento e insights](./images/vm-monitoramento-insights.png)

---

### 7. Encerramento e Otimização de Custos

- Desliguei a VM após o uso para evitar cobranças  
- Explorei opções como [Máquinas Virtuais de Spot](https://learn.microsoft.com/pt-br/azure/virtual-machines/spot-vms) para cenários futuros

---

## 📸 Capturas de Tela

As imagens do processo estão organizadas na pasta `/images`, incluindo:

- Criação da VM  
- Configuração de rede e segurança  
- Conexão remota via RDP  
- Monitoramento de recursos  

---

## 📚 Links Úteis

- [Documentação Oficial do Azure sobre VMs](https://azure.microsoft.com/pt-br/products/virtual-machines/)  
- [Guia de Criação de VM no Portal do Azure](https://learn.microsoft.com/pt-br/azure/virtual-machines/windows/quick-create-portal)  
- [Guia de Markdown no GitHub](https://docs.github.com/pt/github/writing-on-github)

---

## ✅ Conclusão

Este desafio foi essencial para consolidar meu entendimento sobre infraestrutura na nuvem. Aprendi a criar, configurar e gerenciar uma máquina virtual no Azure, além de aplicar práticas de documentação técnica com GitHub. Estou mais preparado para ambientes reais e para avançar rumo à certificação **AZ-900: Microsoft Azure Fundamentals**.

---

