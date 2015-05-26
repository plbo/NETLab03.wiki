Interfejs ICalculator zawiera jedną operację:
* Nazwa: Calc
* Typ zwracany: double
* Parametry: brak
Interfejs ICalculator jest bezpośrednio implementowany przez klasę SingleValueCalculator, której pozostałe składowe to:
* Publiczna właściwość (get/set) o nazwie Value i typie double
* Publiczny konstruktor z parametrem typu double, który jest przypisywany do właściwości
* Implemetnacja metody Calc polega na zwróceniu wartości właściwości Value

Interfejs ICalculator jest dziedziczony przez dwa interfejsy:
* IUnaryCalculator – dla operacji, które bazują na pojedynczym wyniku innej operacji, np. wywołanie funkcji, której argument jest wyliczany z sumy, sin(x + y)
* IBinaryCalculator – dla operacji, które mają dwie składowe, np. operacje dodawania x + y

IUnaryCalculator
* Zawiera dodatkową właściwość (get/set) o nazwie InnerCalculator i typu ICalculator

IBinaryCalculator
* Zawiera dodatkowe dwie właściwości (get/set) typu ICalculator o nazwach Left i Right

W projekcie można zdefiniować dwie klasy abstrakcyjne:
* BinaryCalculator – klasa odpowiedzialna za dokonywanie „nieznanych” operacji na dwóch innych obiektach implementujących ICalculator
* FunctionCalculator – klasa odpowiedzialna za wywołanie „nieznanych” funkcji

BinaryCalculator:
* Implementuje interfejs IBinaryCalculator
* Posiada implementacje dla właściwości Left i Right (metody get/set)
* Metoda Calc (przychodząca z interfejsu) jest publiczna i abstrakcyjna

FunctionCalculator:
* Implementuje interfejs IUnaryCalculator
* Posiada implementację dla właściwości InnerCalculator (metody get/set)
* Posiada konstruktor, który przyjmuje jako parametr typ ICalculator, który jest przypisany do w/w właściwości
* Posiada dodatkową metodę chronioną i abstrakcyjną o nazwie CallFunction, której parametrem i typem zwracanym jest double
* Posiada implementację publicznej metody Calc (przychodząca z interfejsu), w której ciele jest wywołana metoda abstrakcyjna CallFunction. Argumentem dla CallFunction jest wartość wywołania metody Calc na obiekcie InnerCalculator. Wartość zwrócona przez CallFunction jest wynikiem działania metody Calc.

Po klasie BinaryCalculator dziedziczą dwie nieabstrakcyjne klasy:
* PlusCalculator – odpowiedzialna za realizację operacji dodawania
* MultiplyCalculator  – odpowiedzialna za realizację operacji mnożenia

Obie klasy:
* Przesłaniają i dostarczają implementację dla metody Calc
* Odpowiednio dodają/mnożą wyniki wywołania metody Calc dla właściwości Left i Right

Po klasie FunctionCalculator dziedziczą dwie nieabstrakcyjne klasy:
* SinusFunctionCalculator - odpowiedzialna za realizację wywołania funkcji sinus (Math.Sin)
* LogFunctionCalculator – odpowiedzialna za realizację wywołania funkcji logarytm naturalny (Math.Log)

Obie klasy:
* Przesłaniają i dostarczają implementację dla metody CallFunction
* W ramach implementacji metody CallFunction:
  * Parametr jest przekazywany do odpowiedniej funkcji matematycznej (sin/log)
  * Wartość funkcji matematycznej jest wartością zwracaną przez metodę CallFunction
* Dostarczają konstruktor z parametrem typu ICalculator, który jest przekazywany jest do konstruktora klasy bazowej

Należy utworzyć nową klasę w projekcie testowym (MyCalculator.Tests)
Klasę należy opatrzyć atrybutem TestClass z przestrzeni nazw Microsoft.VisualStudio.TestTools.UnitTesting
Każdą z metod (właściwych testów) należy opatrzeć atrybutem TestMethod z przestrzeni nazw: Microsoft.VisualStudio.TestTools.UnitTesting
Należy przetestować zachowanie odpowiedniej hierarchii obiektów w testach:

1. (1 + 2) * (4 + 6) //Oczekiwany wynik 30
1. ( sin(Math.PI) + sin(Math.PI / 2) ) //Oczekiwany wynik 1.0
1. (( log(Math.E)  * 6) + 4) * 10 //Oczekiwany wynik 100

Porównania z wartością oczekiwaną należy dokonywać za pomocą metody Assert.AreEqual
Należy pamiętać o reprezentacji liczb zmiennoprzecinkowych w pamięci






