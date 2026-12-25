# Angel-App
Agroadmin
npx create-expo-app@latest app --template blank
unzip -o finca-mvp.zip -d app
cd app
npx expo install expo-sqlite expo-file-system expo-sharing expo-document-picker expo-print expo-secure-store expo-local-authentication react-native-safe-area-context
npx eas-cli@latest login
npx eas-cli@latest build -p android --profile preview
