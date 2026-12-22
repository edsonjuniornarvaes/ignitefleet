# ignitefleet (Ignite Fleet)

App de estudo do Ignite (Rocketseat, 2023): gestão de uso de veículos de frota — login com Google, registro de saída/chegada com placa e descrição, rastreamento de localização em background, mapa do trajeto e histórico sincronizado via Realm/MongoDB Atlas, funcionando off-line.

## Stack (original)

- Expo SDK 49 + React Native 0.72 + React 18 + TypeScript
- Realm + `@realm/react` com Atlas Device Sync (flexible sync)
- Google Sign-In via `expo-auth-session`, JWT no Realm App
- `expo-location` + `expo-task-manager` (background), `react-native-maps`
- Styled Components, Phosphor icons, Day.js, NetInfo, Async Storage

## Como rodar (original)

```bash
npm install
cp .env.example .env   # REALM_APP_ID e client IDs do Google
npm start              # dev client
npm run android        # ou npm run ios
```

Exige dev build (módulos nativos), app no MongoDB Atlas com Device Sync e credenciais OAuth do Google; chaves do Google Maps vão em `app.json`.

## Estrutura

```
App.tsx                    # AppProvider/UserProvider/RealmProvider, tema, NetInfo
src/
  screens/                 # SignIn, Home, Departure (saída), Arrival (chegada)
  components/              # Map, Locations, CarStatus, HistoricCard, inputs etc.
  libs/realm/              # contexto Realm + schemas Historic/Coords
  libs/asyncStorage/       # localização e fila de sincronização
  tasks/backgroundLocationTask.ts
  routes/                  # native stack
  theme/ utils/            # tema, placa, endereço, configurações
android/ ios/              # projetos nativos
```

## Status — atualização BLOQUEADA (2026-12-21)

Tentativa de update para Expo 58/React 19/Realm 20/`@realm/react` 0.20 ficou em **PR draft**: o Atlas Device Sync foi descontinuado e as APIs de sync/auth foram removidas do `@realm/react` atual (`AppProvider`, `UserProvider`, `useUser`, `useApp`, `Realm.Credentials`, `OpenRealmBehavior*` não existem mais), gerando 51 erros de `tsc` concentrados em App/SignIn/Home/Departure/Arrival/libs/realm. Não é bump de versão: exige decisão de arquitetura — por exemplo Realm apenas local + autenticação própria, ou trocar a sincronização por outra solução (PowerSync, WatermelonDB, backend próprio).

Na tentativa também foram: adicionadas deps que faltavam no `package.json` (async-storage, netinfo, maps, task-manager, toast-message), env migrada para `EXPO_PUBLIC_*` e tipos do tema Styled Components corrigidos. `npm install` passou; `tsc --noEmit` **não** está verde pelos motivos acima e nenhum build nativo foi testado. A branch `main` segue na versão original (Expo 49) até essa decisão.
