# Стиль кода в языке C#
Требования к стилю кода на языке C#
## Стиль именования
### Таблица стилей именования
| Элемент | Стиль именования  |
| ------------ | ------------ |
| Типы и с пространства имён | **UpperCamelCase** |
| Интерфейсы | **IUpperCamelCase** |
| Типы-параметры | **TUpperCamelCase** |
| Методы | **UpperCamelCase** |
| Свойства | **UpperCamelCase** |
| События | **UpperCamelCase** |
| Локальные переменные | **lowerCamelCase** |
| Локальные константы | **lowerCamelCase** |
| Параметры | **lowerCamelCase** |
| Поля (не private) | **UpperCamelCase** |
| Поля (private) | **_lowerCamelCase** |
| Поля (static private)  | **_lowerCamelCase** |
| Константные поля (не private) | **UpperCamelCase**  |
| Константные поля (private) | **UpperCamelCase** |
| Поля (static readonly private) | **UpperCamelCase** |
| Поля (static readonly, не private) | **UpperCamelCase** |
| Элементы перечислений | **UpperCamelCase** |
| Локальные функции | **UpperCamelCase** |
| Прочее |  **UpperCamelCase** |

### Примеры с наиболее частыми элементами
Пространство имен, интерфейс, методы, типы-параметры, свойства:

```C#
    namespace EntropyCalculator.EntropyAnalyzers
    {
        interface IAnalysisResult<in T>
        {
            int GetCount(T value);
            double GetProbability(T value);
            int Length { get; }
            int TotalSumm { get; }
            void Add(T value);
            void Add(T value, int count);    
            double Entropy { get; }
        }
    }
```
	
Пространство имён, класс, приватное поле, свойства, индексатор, приватные и публичные методы, локальные переменные:
```C#
    namespace EntropyCalculator.EntropyAnalyzers
    {
        public class EntropyAnalysisResults<T> : IAnalysisResult<T>
        {
            private List<T> _valuesList;
            private List<int> _countList;
    
            public EntropyAnalysisResults()
            {
                ...
            }
    
            public EntropyAnalysisResults(IList<T> values, IList<int> countList)
            {
                ...
            }
    
            public int TotalSumm => GetCountListSumm();
			
	    public int Length => _valuesList.Count;
    
            public int this[T value] => GetCount(value);
			
	    public double Entropy => CalculateEntropy(2);
    
            public void Add(T value)
            {
                int index = _valuesList.IndexOf(value);
                ...
            }       
    
            public int GetCount(T value)
            {
                ...
            }            
    
            private int GetCountInternal(T value)
            {
                ...
            }
    
            private double CalculateEntropy(int logBase)
            {
               ...
            }
        }
    }
```

### Линтеры
В качестве линтера используется дополнение Resharper для Visual Studio

# Unity
## Структура проекта в Unity
- Все файлы скриптов должны храниться в поддиректориях папки Scripts
- Иеархия файлов скриптов должна соответствовать иерархии пространств имён
- Все изображения должны храниться в поддиректориях папки Images
- Иерархия медиа-файлов должна быть логически обоснована
- Файлы префабов Unity должны храниться в поддиректориях папки Prefabs
- Иерархия файлов-префабов должна соответствовать иерархии пространств имён управляющих скриптов

## Требования к программированию сущностей Unity
- Метод Update() класса MonoBehaviour запрещен к использованию. Управляющий скрипт должен регистрировать свой обработчик обновления в Менеджере Поведения
- Запрещено сквозное обращение к элементам Unity API, если объект является пользвовательским наследником класса MonoBehaviour. Пользовательский объект должен предоставлять свой интерфейс-обертку для взаимодействия с Unity API.
- Если объект является списко-подобным (имеет встроенную коллекцию и допускает обращение к хранимым элементом), то объект (по возможности) должен наследоваться от IEnumerable или производного интерфейса (ICollection, IList и т.д.)
- Прямая передача в качестве параметров пользовательских наследников MonoBehaviour нежелательно. Следует по возможности передавать объект интерфейса.