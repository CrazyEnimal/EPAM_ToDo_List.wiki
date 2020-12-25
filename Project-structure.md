
    /* 
        Класс пользователя. 
    */
    "member" : {
        *"id" : Int,
        *"username" : String,
        "firstName" : String,
        "lastName" : String,
        *"email" : String,
        *"password" : String,
        "role" : Enum(superuser, user, guest),
    },

    /*
        Класс задачи.
        Содержит в себе создателя, отдельное поле выполнен или нет,
        Заголовок, описание задачи, статус выполнения (Могут быть разные от проекта к проекту
        нужно подумать о заведении сразу дефолтных таких как backlog, in progress, checking...
        плюс возможность расширения своими необходимыми на проекту),
        событие (может разное, плюс возможность интегрировать наверное, так что изначально обозначил интефейсом
        с возможними классами),
        фоловеры (те кто отслеживает эту задачу, могут оставлять коментарии, притом если человк не был фоловером
        но оставил коментарий то он автоматом должен становиться фоловером),
        ну и сами сообщения, куда же без них. Сообщения должны быть двух типов (ПРосто, которое оставил пользователь
        и сообщение хранящие историб изменений, например (сменилась dueDate, сменился статус, сменился супервайзер и ТД..))

    */
    "task" : {
        *"id" : Int,
        *"creator" : member.id,
        "isComplete" : bool,
        "title" : String,
        "description" : String,
        "status" : status.id,
        "events" : event[id],
        "folowers" : member[id],
        "messages" : message[id]
    },

    /* 
        Собственно сами статусы, которые можно создавать отдельно,
        видимо они будут храниться в отдельной тблице привязанной к проекут или команде.
    */
    "status" : {
        *"id" : Int,
        *"creator" : member.id,
        "projects" : project[id],
        "title" : String
    },

    /* 
        Собитие, как сообщалось ранее описывается интерфейсом.
    */
    "event" : {
        *"id" : Int,
        "type" : eventTypeInteface,
    },

    /*
        Реализация интерфейса события, по идее нужна только дата,
        которая будет отображаться в таске, но т.к. события могут иметь и другой функционал,
        для создани янпоминалок например, то это будет оговоариваться отдельно.
    */
    "eventTypeInterface" : {
        "methods" : {
            getDate();
        }
    },
    
    /*
        Общий вид описания класса Объект События.
        Омплементирует в себя интерфейс.
        в поле тип, описываются разные реализации объектов.
    */
    "eventTypeObject" : {
        "implements" : eventTypeInteface,
        "type" : extended {
            dueDate : { "date" : Instant },
            repeateDate : {
            message    "date" : Instant, 
                "startRepeatingDate" : Instant,
                "period" : enum(DAY, WEAK, MONTHS, CVARTER, YEAR)
                },
            startDate : { "date" : Instant }
        }
    },
    
    /*
        Объект класса сообщение, необходим для тасков.
        Внутри имеет ссылку на тип сообщения описанную интерфейсом.
    */
    "message" : {
        *"id" : Int,
        "creator" : member.id,
        "date" : Instant,
        "type" : messageTypeInteface
    },

    /*
        Реализация интерфейса сообщения, по идее должна описывать лишь один метод
    */
    "messageTypeInteface" : {
        "methods" : {
            getMessage();
        }
    },

    /*
        Общее описание объектов типа message
        В данный момент включает два типа,
        сообщение от пользователя,
        сообщение от системы, промаркированное пользователем сделавшим изменения.
    */
    "messageTypeObject" : {
        "implements" : messageTypeInteface,
        "type" : extended {
            "memberMessage" : { "message" : String },
            "changeMessage" : { "message" : String }
        }
    },

    /*
        Описание обхъекта команда.
        Содержит не так уж и много.
        создателя, название, назначаемого ответственного, пока не ясно зачем,
        мемберов команды, и проекты созданные в рамках этой комманды.
    */
    "team" : {
        *"id" : Int,
        *"creator" : member.id,
        "title" : String,
        "supervisor" : member.id,
        "members" : member[id],
        "projects" : project[id]
    },

    /*
        Описание объекта проект.
        Так-же содержит создателя,
        назвние проекта, супервайзера (Пока тоже не ясно зачем),
        мемберов и таски на проекте.
    */
    "project" : {
        *"id" : Int,
        *"creator" : member.id,
        "title" : String,
        "supervisor" : member.id,
        "members" : member[id],
        "tasks" : task[id]
    }
