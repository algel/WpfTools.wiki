Библиотека WpfToolset представляет собой набор компонентов используемых мной при разработке настольных WPF приложений

Основные компоненты:
* **ObservableCollectionEx{T}** - наследует ObservableCollection и позволяет отключать уведомления об изменении (для массовых изменений) и предоставляет информацию о добавленных и удаленных элементах между отключением и включением уведомлений.
* **CollectionView{T}** - обобщенная версия CollectionView
* **IndexProperty** - позволяет определять индексированные свойства (от 1 до 3 измерений)
* **GridEx** - наследник **System.Windows.Controls.Grid**, дополнительно позволяет описать строки и колонки таблицы с помощью строки, например:  
`<prefix:GridEx RowDefinitionsScript="[3]Auto;*" ColumnDefinitionScript="Auto;*">`
* **StackGrid** - наследник **GridEx**, автоматически присваивает вложенным элементам свойства Grid.Row и Grid.Column в порядке их определения в разметке
* **ViewModelCommand** - реализация **System.Windows.Input.ICommand** с дополнительными возможностями.
* **ViewModelCommandManager** - контейнер и фабрика для **ViewModelCommand**