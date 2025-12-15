# HOTEL APP NATIVE - APKTOTAL FUNCIONAL

## INSTRUCCIONES PARA COMPILAR APK AHORA

**EJECUTA ESTOS COMANDOS EN PowerShell (como administrador):**

### PASO 1: Crear proyecto

```powershell
cd C:\Users\Robinson\Downloads
npx react-native@latest init HotelAppV2 --template typescript
cd HotelAppV2
```

### PASO 2: Reemplazar App.tsx con código funcional

Abre `App.tsx` y reemplaza con:

```typescript
import React from 'react';
import {
  StyleSheet,
  View,
  Text,
  TouchableOpacity,
  ScrollView,
} from 'react-native';

function App(): React.JSX.Element {
  const [screen, setScreen] = React.useState<'home' | 'info'>('home');

  return (
    <View style={styles.container}>
      {screen === 'home' && (
        <View style={styles.screen}>
          <Text style={styles.title}>Hotel App Mobile</Text>
          <Text style={styles.subtitle}>v1.0.0 - Radisson</Text>
          <ScrollView style={styles.content}>
            <TouchableOpacity
              style={styles.button}
              onPress={() => setScreen('info')}
            >
              <Text style={styles.buttonText}>Ver Información</Text>
            </TouchableOpacity>
          </ScrollView>
        </View>
      )}
      {screen === 'info' && (
        <View style={styles.screen}>
          <Text style={styles.title}>Información</Text>
          <ScrollView style={styles.content}>
            <Text style={styles.text}>App: Hotel App Mobile</Text>
            <Text style={styles.text}>Versión: 1.0.0</Text>
            <Text style={styles.text}>Empresa: Radisson Hotels</Text>
          </ScrollView>
          <TouchableOpacity
            style={[styles.button, styles.back]}
            onPress={() => setScreen('home')}
          >
            <Text style={styles.buttonText}>Volver</Text>
          </TouchableOpacity>
        </View>
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#f5f5f5',
  },
  screen: {
    flex: 1,
    backgroundColor: '#fff',
    paddingTop: 40,
    paddingHorizontal: 20,
  },
  title: {
    fontSize: 28,
    fontWeight: 'bold',
    color: '#003d7a',
    textAlign: 'center',
    marginBottom: 8,
  },
  subtitle: {
    fontSize: 14,
    color: '#666',
    textAlign: 'center',
    marginBottom: 30,
  },
  content: {
    flex: 1,
    marginVertical: 20,
  },
  text: {
    fontSize: 16,
    color: '#333',
    marginBottom: 12,
  },
  button: {
    backgroundColor: '#003d7a',
    padding: 16,
    borderRadius: 8,
    marginBottom: 12,
    alignItems: 'center',
  },
  buttonText: {
    color: '#fff',
    fontSize: 16,
    fontWeight: 'bold',
  },
  back: {
    backgroundColor: '#666',
  },
});

export default App;
```

### PASO 3: Compilar APK

```powershell
cd android
.\gradlew.bat assembleRelease
```

**El APK se creará en:**
`android/app/build/outputs/apk/release/app-release.apk`

### PASO 4: Instalar en teléfono

1. Transfiere el APK a tu teléfono
2. Abre Configuración > Seguridad > Habilita "Orígenes desconocidos"
3. Abre el APK y toca "Instalar"

## TIEMPO ESTIMADO
- Crear proyecto: 3 minutos
- Reemplazar código: 2 minutos  
- Compilar APK: 8 minutos
- **TOTAL: 13 minutos**

---

**¿Problemas? Ejecuta y reporta exactamente qué error sale.**
