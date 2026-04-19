### Objetivo do Projeto

Criar um app simples (ex: uma tela de boas-vindas ou um app de perfil), com suporte aos idiomas:

Português

Inglês

Espanhol

🛠️ Passo a Passo do Projeto
### 1. Criar o Projeto Android

No Android Studio:

Vá em File > New > New Project

Escolha um template simples como "Empty Activity"

Nomeie o projeto (ex: MultiLanguageApp)

Selecione Kotlin como linguagem

Finalize a criação

### 2. Criar os arquivos de tradução

No diretório res/, crie subpastas específicas para cada idioma:

res/
├── values/                 → padrão (geralmente inglês)
│   └── strings.xml
├── values-pt/              → português
│   └── strings.xml
├── values-es/              → espanhol
│   └── strings.xml

### 3. Adicionar traduções em cada strings.xml
res/values/strings.xml (Inglês - padrão):
<resources>
    <string name="app_name">MultiLanguage App</string>
    <string name="welcome">Welcome</string>
    <string name="description">This is a multilingual app.</string>
</resources>

res/values-pt/strings.xml (Português):
<resources>
    <string name="app_name">App Multilíngue</string>
    <string name="welcome">Bem-vindo</string>
    <string name="description">Este é um aplicativo multilíngue.</string>
</resources>

res/values-es/strings.xml (Espanhol):
<resources>
    <string name="app_name">Aplicación Multilingüe</string>
    <string name="welcome">Bienvenido</string>
    <string name="description">Esta es una aplicación multilingüe.</string>
</resources>

### 4. Usar as strings no layout
Exemplo: res/layout/activity_main.xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:padding="24dp">

    <TextView
        android:id="@+id/txtWelcome"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/welcome"
        android:textSize="24sp"
        android:textStyle="bold" />

    <TextView
        android:id="@+id/txtDescription"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/description"
        android:layout_marginTop="16dp"
        android:textSize="18sp" />
</LinearLayout>

### 5. Testar o app em diferentes idiomas

No emulador ou dispositivo:

Vá até Configurações > Sistema > Idiomas

Altere o idioma do sistema para Inglês, Espanhol ou Português

Reabra o app

O conteúdo será exibido automaticamente no idioma correspondente

Dica Extra: Suporte a RTL (idiomas da direita para a esquerda)

Se quiser expandir ainda mais, pode adicionar suporte a idiomas como árabe ou hebraico e testar com:

android:supportsRtl="true"


### Adicionado no AndroidManifest.xml na tag <application>.

📂 Estrutura Final esperada
MultiLanguageApp/
├── res/
│   ├── layout/
│   │   └── activity_main.xml
│   ├── values/
│   │   └── strings.xml (EN)
│   ├── values-pt/
│   │   └── strings.xml (PT)
│   ├── values-es/
│   │   └── strings.xml (ES)
├── java/.../MainActivity.kt

### Conclusão

Com esse projeto, você terá:

Aplicado boas práticas de internacionalização

Aprendido a organizar strings por idioma

Criado uma base reutilizável para apps multilíngues

