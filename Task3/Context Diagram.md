@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

Person_Ext(client, "Клиент", "Новый или действующий клиент банка")

System_Boundary(boundary, "Банк") {
    System(website, "Сайт", "Публичный сайт банка")
    System(internet_bank, "Интернет-Банк", "Личный кабинет клиента")
    System(call_center, "Колл-центр", "Телефонный канал обслуживания")
    System(front_office, "Фронт-офис", "Продажи, обслуживание клиентов")
    System(back_office, "Бэк-офис", "Обработка заявок, документооборот")
}

System_Ext(sms, "СМС-шлюз", "Поддерживает IT-отдел банка, взаимодействуя с телеком-оператором")
System_Ext(buro, "Бюро кредитных историй", "Внешняя система, которая предоставляет данные через REST API")

' Основные потоки заявки на депозит
Rel(client, website, "Оформляет заявку через сайт", "HTTPS")
Rel(client, internet_bank, "Открывает депозит в ЛК", "HTTPS")
Rel(client, call_center, "Звонит для оформления", "Телефон")
Rel(client, front_office, "Приходит в отделение", "Личный визит")

' Внутренние взаимодействия
Rel(website, back_office, "Передает заявку", "API")
Rel(internet_bank, back_office, "Передает заявку", "API")
Rel(call_center, back_office, "Консультирует и передает заявку", "Внутренняя система")
Rel(front_office, back_office, "Направляет на обработку", "Workflow")
Rel(back_office, front_office, "Возвращает результат", "Workflow")
Rel(back_office, buro, "Запрос данных")

' Обратная связь с клиентом
Rel(call_center, client, "Уведомляет о статусе", "Звонок")
Rel(back_office, sms, "Уведомляет клиентов")
Rel(sms, client, "Уведомляет о статусе", "SMS" )

@enduml