**Warning: The information on this page is deprecated as of version 1.5.0.**

RMPickerViewController contains two buttons whose titles can be localized. You can assign a localized title for every one of the three buttons in the following way:
```objc
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    [RMPickerViewController setLocalizedTitleForCancelButton:@"Abbrechen"];
    [RMPickerViewController setLocalizedTitleForSelectButton:@"Auswählen"];
    
    //...
    
    return YES;
}
```

If you want to support multiple localizations you can make use of `NSLocalizedString(...)`.

# Available localizations
(You are welcome to extend this list. If you do please consider to also extend the list of [RMDateSelectionViewController](https://github.com/CooperRS/RMDateSelectionViewController/wiki/Localization))

* English
  * Cancel -> Cancel
  * Select -> Select
* French
  * Cancel -> Annuler
  * Select -> Sélectionner
* German
  * Cancel -> Abbrechen
  * Select -> Auswählen
* Chinese (Simplified)
  * Cancel -> 取消
  * Select -> 选择
* Chinese (Traditional)
  * Cancel -> 取消
  * Select -> 選擇
* Spanish
  * Cancel -> Cancelar
  * Select -> Seleccionar
* Dutch
  * Cancel -> Annuleer
  * Select -> Selecteer
* Russian
  * Cancel -> Отменить
  * Select -> Выбрать
* Vietnamese
  * Cancel -> Thoát
  * Select -> Chọn
* Swedish
  * Cancel -> Avbryt
  * Select -> Välj
* Czech
  * Cancel -> Zrušit
  * Select -> Vybrat
* Portuguese
  * Cancel -> Cancelar
  * Select -> Selecionar
* Polish
  * Cancel -> Anuluj
  * Select -> Wybierz
* Danish
  * Cancel -> Annuller
  * Select -> Vælg
* Korean
  * Cancel -> 취소
  * Select -> 선택
* Greek
  * Cancel -> Άκυρο
  * Select -> Επιλογή