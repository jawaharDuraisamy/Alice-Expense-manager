ALICE EXPENSE MANAGER - FIREBASE DEPLOY PACKAGE
Firebase project: my-expense-manager-43436

முக்கியம்:
இந்த ZIP-ல் V3 HTML மற்றும் Firebase Hosting configuration உள்ளது.
இது தானாக deploy ஆகாது. GitHub repository-யில் upload செய்து Firebase service-account secret சேர்த்த பிறகே deploy ஆகும்.

ANDROID PHONE-ல் செய்ய வேண்டியது:
1. ZIP-ஐ extract செய்யவும்.
2. GitHub-ல் புதிய repository உருவாக்கவும் (உதா: alice-expense-manager).
3. இந்த ZIP-ல் உள்ள எல்லா files/folders-ஐ repository-யின் root-ல் upload செய்யவும். குறிப்பாக public/index.html, firebase.json, .firebaserc, .github/workflows/firebase-hosting-deploy.yml இருக்க வேண்டும்.
4. Firebase Console > Project settings > Service accounts > Generate new private key. JSON key-ஐ யாரிடமும் பகிர வேண்டாம்.
5. GitHub repository > Settings > Secrets and variables > Actions > New repository secret.
   Name: FIREBASE_SERVICE_ACCOUNT_MY_EXPENSE_MANAGER_43436
   Secret value: downloaded service-account JSON முழுவதையும் paste செய்யவும்.
6. GitHub repository-ல் Actions tab > Deploy to Firebase Hosting workflow > Run workflow.
7. முடிந்ததும் https://my-expense-manager-43436.web.app/ திறந்து சோதிக்கவும்.

பாதுகாப்பு:
Service-account JSON-ஐ chat-ல் அனுப்பாதீர்கள்; public repository-ல் upload செய்யாதீர்கள்.
இந்த deploy workflow Hosting files-ஐ மட்டும் deploy செய்கிறது; Firestore/Auth rules அல்லது database data-ஐ மாற்றாது.
