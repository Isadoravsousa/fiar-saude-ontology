# Simulação visual: diagnóstico de doença crônica

## Instâncias do caso

```mermaid
flowchart TB
    PACIENTE["Paciente<br/>SecretOwner + SecretHolder"]
    MEDICO["Médico responsável<br/>SecretHolder"]
    HOSPITAL["Hospital"]
    DOENCA["Doença crônica"]
    DIAGNOSTICO["Diagnóstico"]
    REGISTRO["Registro clínico"]
    ADMIN["Profissionais administrativos<br/>Nescient"]

    PACIENTE --- ATENDIMENTO{{"ClinicalCare"}}
    MEDICO --- ATENDIMENTO
    HOSPITAL --- ATENDIMENTO

    PACIENTE --- CASO{{"ChronicDiseaseDiagnosis"}}
    MEDICO --- CASO
    HOSPITAL --- CASO
    REGISTRO --- CASO

    CASO -->|"diagnoses"| DOENCA
    CASO -->|"hasSecretContent"| SECRETO["Secretum<br/>conteúdo confidencial"]

    HOSPITAL -->|"maintains"| REGISTRO
    REGISTRO -->|"records"| CASO

    SECRETO -->|"deve permanecer confidencial"| PACIENTE
    PACIENTE -->|"conhece"| SECRETO
    MEDICO -->|"conhece"| SECRETO
    ADMIN -->|"não deve conhecer"| SECRETO

    PACIENTE -.->|"medo de divulgação pessoal e profissional"| INTENCAO["Owner Consequential Belief<br/>+ Secret Keeping Intention"]
    INTENCAO -.->|"previne revelação"| OBJETIVO["Prevent Revelation Goal"]

    classDef person fill:#dbeafe,stroke:#1d4ed8,color:#111827
    classDef organization fill:#dcfce7,stroke:#15803d,color:#111827
    classDef secret fill:#fee2e2,stroke:#b91c1c,color:#111827
    classDef record fill:#fef3c7,stroke:#b45309,color:#111827
    classDef relator fill:#ede9fe,stroke:#6d28d9,color:#111827
    classDef nesciant fill:#f3f4f6,stroke:#4b5563,color:#111827

    class PACIENTE,MEDICO person
    class HOSPITAL organization
    class SECRETO,INTENCAO,OBJETIVO secret
    class DOENCA,DIAGNOSTICO,REGISTRO record
    class ATENDIMENTO,CASO relator
    class ADMIN nesciant
```

## Leitura do diagrama

- O paciente desempenha simultaneamente os papéis de `SecretOwner` e `SecretHolder`.
- O médico responsável desempenha `SecretHolder`.
- `ChronicDiseaseDiagnosis` relaciona o paciente, o médico, o hospital e o registro clínico à doença crônica.
- `Secretum` representa o conteúdo proposicional confidencial do diagnóstico.
- O hospital mantém o registro clínico, que registra o diagnóstico.
- Os profissionais administrativos fazem parte do coletivo que deve permanecer nesciêntico.
- A intenção de confidencialidade protege o paciente contra impactos pessoais e profissionais.

## Resumo das classes da ontologia

```mermaid
classDiagram
    class Person
    class Patient
    class ResponsiblePhysician
    class AdministrativeProfessional
    class Hospital
    class MedicalRecord
    class Disease
    class ChronicDisease
    class Secret
    class Secretum
    class SecretHolder
    class SecretOwner
    class Nescient
    class CollectiveOfNescients
    class ClinicalCare
    class ChronicDiseaseDiagnosis

    Person <|-- Patient
    Person <|-- ResponsiblePhysician
    Person <|-- AdministrativeProfessional
    Disease <|-- ChronicDisease
    SecretOwner <|-- Patient
    SecretHolder <|-- Patient
    SecretHolder <|-- ResponsiblePhysician
    Nescient <|-- AdministrativeProfessional

    ClinicalCare o-- Patient
    ClinicalCare o-- ResponsiblePhysician
    ClinicalCare o-- Hospital

    ChronicDiseaseDiagnosis o-- Patient
    ChronicDiseaseDiagnosis o-- ResponsiblePhysician
    ChronicDiseaseDiagnosis o-- Hospital
    ChronicDiseaseDiagnosis o-- MedicalRecord
    ChronicDiseaseDiagnosis --> ChronicDisease : diagnoses
    ChronicDiseaseDiagnosis --> Secretum : hasSecretContent
    Hospital --> MedicalRecord : maintains
    MedicalRecord --> ChronicDiseaseDiagnosis : records

    Secret o-- Secretum : has propositional content
    CollectiveOfNescients o-- Nescient
```
