## Pro vytvoření nového barevného tématu je třeba:
1. Vytvořit nové barvy v `res/values/colors.xml`

2. Vytvořit nové téma v `res/values/styles.xml`

3. Vytvořit nové téma pro AlertDialogy v `res/values/styles.xml`

4. Přidat radio button do `res/layout/settings_theme.xml`

5. Upravit metodu `Setup_Theme()` v `java/[PACKAGE_NAME]/Activities/SettingsActivity.java`. Téma je potřeba přidat do obou switchů

6. Upravit metodu `loadTheme()` v `java[PACKAGE_NAME]/Tools/ThemeManager.java`. Opět je potřeba přidat téma do switche