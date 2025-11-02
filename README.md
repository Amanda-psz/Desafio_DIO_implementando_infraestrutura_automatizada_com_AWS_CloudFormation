# 🌐 Desafio: Implementando Infraestrutura Automatizada com AWS CloudFormation

Este repositório faz parte de um laboratório prático com o objetivo de implementar **infraestrutura automatizada** na AWS utilizando **AWS CloudFormation**.  
O objetivo principal é consolidar os conceitos de **Infrastructure as Code (IaC)**, automatizando a criação de recursos e documentando o processo de forma detalhada.

---

## ☁️ Descrição do Desafio

O desafio consiste em criar uma infraestrutura automatizada usando um **template CloudFormation**.  

---

## 🚀 Passo a Passo da Implementação

1. Acesse o console da **AWS**.  
2. Navegue até **CloudFormation → Create Stack → With new resources (standard)**.  
3. Faça o upload do arquivo `template.yaml`.  
4. Clique em **Next** e preencha as informações da stack (nome, tags etc.).  
5. Revise todas as configurações e clique em **Create Stack**.  
6. Aguarde até que o status da stack seja **CREATE_COMPLETE**.  
7. Vá até o serviço **EC2** e verifique a instância criada.  

> 💡 **Dica:** Certifique-se de que a **AMI** e o **KeyPair** estão corretos para a sua região.

---

## 💡 Insights e Aprendizados

- O **CloudFormation** permite automatizar e padronizar a criação de recursos na AWS.  
- Templates em **YAML** são legíveis, fáceis de manter e reutilizar.  
- Pequenas alterações no template podem atualizar ou recriar recursos de forma segura.  
- Documentar o processo ajuda a fixar o aprendizado e serve como material de referência.  
- A prática reforça o conceito de **Infrastructure as Code (IaC)**, essencial para ambientes escaláveis e reproduzíveis.

---

## 🧰 Tecnologias Utilizadas

- **AWS CloudFormation**  
- **AWS EC2**  
- **YAML**  
- **GitHub**  

---

## 🏁 Conclusão

O desafio permitiu:

- Automatizar a criação de recursos na AWS de forma prática.  
- Consolidar conhecimentos de **IaC** com **CloudFormation**.  
- Criar documentação clara e organizada para futuras consultas e compartilhamento.
