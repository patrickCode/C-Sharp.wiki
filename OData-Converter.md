## Test Cases
Sl |Original Expression|Converter Expression| Remarks|
---|------------------|----------------------|----
1 | Name eq 'TestName' | Name eq 'TestName'|Simple Single Expression|
2 | Id eq 786 | ProductId eq 786|Single Expression with change in Property Name|
3 | Details/Description eq 'Dummy_Desc' | DetailsDescription eq 'Dummy_Desc' | Single Expression with Nested Property|
4 | Details/Lang/Name eq 'English' | DescriptionLanguageName eq 'English' | Single Expression with Double Nested Property |
5 | Name eq 'DummyName' and Details/Lang/Name eq 'English' | Name eq 'DummyName' and DescriptionLanguageName eq 'English'| Double Expression with AND|
6 | Id eq 907 or Details/Lang/Name eq 'English' | ProductId eq 907 or DescriptionLanguageName eq 'English'| Double Expression With OR|
7 | (Name eq 'DummyName') and (Details/Lang/Name eq 'English') | Name eq 'DummyName' and DescriptionLanguageName eq 'English'| Double Expression With ignorable parenthesis|

------------

