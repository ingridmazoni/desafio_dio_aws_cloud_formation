# desafio_dio_aws_cloud_formation


O AWS CloudFormation é um serviço da AWS que permite criar, gerenciar e provisionar recursos de infraestrutura (como EC2, S3, RDS, IAM, etc.) de forma automatizada usando arquivos de template em formato YAML ou JSON. Com ele, você define toda a arquitetura da sua aplicação como código, facilitando replicação, versionamento e automação de ambientes na nuvem.

Para criar uma stack no AWS CloudFormation, siga estes passos básicos:
Crie um arquivo de template (YAML ou JSON) definindo os recursos desejados.
No console AWS, acesse CloudFormation e clique em Create stack.
Faça upload do template ou informe o caminho no S3.
Preencha os parâmetros necessários e avance.
Revise e clique em Create stack.

AWSTemplateFormatVersion: '2010-09-09'
Resources:
  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t2.micro
      ImageId: ami-0abcdef1234567890

Para criar uma stack de firewall no AWS CloudFormation, normalmente utiliza-se o recurso AWS::EC2::SecurityGroup para definir regras de firewall (controle de acesso de rede). Veja um exemplo básico de template YAML que cria um Security Group permitindo acesso à porta 80 (HTTP):

AWSTemplateFormatVersion: '2010-09-09'
Resources:
  MyFirewallSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Permite acesso HTTP
      VpcId: vpc-xxxxxxxx
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0
      SecurityGroupEgress:
        - IpProtocol: -1
          FromPort: 0
          ToPort: 0
          CidrIp: 0.0.0.0/0

Substitua vpc-xxxxxxxx pelo ID da sua VPC. Esse template pode ser usado para criar a stack pelo console ou CLI do CloudFormation.
