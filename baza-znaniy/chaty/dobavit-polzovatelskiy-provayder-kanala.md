---
title: "Добавление нового провайдера канала"
description: "Реализация пользовательского провайдера канала чатов: веб-сервис, конвертеры, обработчики вложений и отправки."
keywords: [чаты, провайдер канала, OmnichannelMessagingService, IProfileDataProvider, IOutcomeMessageWorker]
platform_version: "1.9"
last_updated: "2026-03-13"
level: advanced
section: "Чаты"
indexed_for_agents: true
source_url: "https://edu.bpmsoft.ru/baza-znaniy/chaty/dobavit-polzovatelskiy-provayder-kanala/?version=1.9"
---
*[База знаний](../../INDEX.md) \| **Чаты***

[↑ К оглавлению](../../INDEX.md)

# Добавление нового провайдера канала

> **Назначение:** пошаговая реализация пользовательского провайдера канала чатов (например, «TestChannel») для приёма и отправки сообщений через BPMSoft.

**Пример:** реализовать пользовательский провайдер канала «TestChannel» для BPMSoft on-site.

## Выбор пакета

В разделе «Управление конфигурацией» выберите или создайте пользовательский **пакет** для ведения разработки. См. [Создать пользовательский пакет](../rabota-s-paketami/sozdat-polzovatelskiy-paket.md). 

Следите за тем, чтобы вся разработка велась в одном пакете, выбранном или созданном в начале. 

## Добавление нового провайдера канала в справочник провайдеров

  1. Откройте дизайнер системы при помощи кнопки ![MainHeaderSchema-SystemDesignerIcon.svg](../../media/upload/rh15grav8pclxigkqesrgd7hfwkkwl44.svg).
  2. В группе пунктов дизайнера системы «Настройка системы» выберите пункт «Справочники».
  3. В справочник «Провайдер канала» добавьте значение «TestChannel».


Рисунок 1 — Добавление нового провайдера в справочник 

![Рисунок 1 — Добавление нового провайдера в справочник](../../media/upload/z2rgf9hneydsyswtsnbcnivl0e17451j.png)  


## Создать таблицы и процедуры для хранения данных нового канала в базе данных

Первый шаг в работе с базой данных — это создание таблицы, которая будет хранить информацию о сообщениях. Таблица должна соответствовать требованиям провайдера, с которым вы собираетесь обмениваться данными. Например, некоторые провайдеры требуют, чтобы вы предоставляли специальный токен для аутентификации при отправке сообщений. Чтобы создать таблицу, вам нужно запустить SQL-скрипт, который выглядит примерно так: 

MSSQL
      
      1. IF OBJECT_ID('TestChannelMsgSettings') IS NULL 
        2. BEGIN
```sql
CREATE TABLE TestChannelMsgSettings(
    Id uniqueidentifier NOT NULL DEFAULT (newid()),
    Token nvarchar(250) NOT NULL DEFAULT (''),
    UserName nvarchar(250) NOT NULL DEFAULT (''),
    CONSTRAINT PK_TestChannelMsgSettings_Id PRIMARY KEY CLUSTERED (Id)
    )
END
```

    
    

PostgreSQL
      
```sql
CREATE TABLE IF NOT EXISTS public."TestChannelMsgSettings" ( 
    "Id" uuid NOT NULL DEFAULT uuid_generate_v4(),
    "Token" character varying(250) COLLATE pg_catalog."default" NOT NULL DEFAULT ''::character varying,
    "UserName" character varying(250) COLLATE pg_catalog."default" NOT NULL DEFAULT ''::character varying,
    CONSTRAINT "PK_TestChannelMsgSettings_Id" PRIMARY KEY ("Id")
    );
```

    
    

_**Примечание.** Название таблицы формируется по шаблону «**НазваниеПровайдера** MsgSettings»._

## Зарегистрировать новый канал в базе данных

Далее необходимо зарегистрировать канал в служебной таблице «Channel», добавив запись, у которой заполнены следующие поля: 

  * «Name» — название канала;
  * «ProviderId» — идентификатор пользовательского провайдера;
  * «MsgSettingsId» — идентификатор записи из таблицы «TestChannelMsgSettings», созданной на предыдущем этапе;
  * «Source» — идентификатор канала в самом мессенджере, отвечающий за определение получателя сообщений.


## Создать веб-сервис для приема сообщений

Для приема сообщений из стороннего сервиса необходимо создать end-point метод, принимающий входящие сообщения. 

  1. В разделе «Управление конфигурацией» создайте схему исходного кода для реализации веб-сервиса при помощи кнопки «Добавить +» → «Исходный код».
  2. В открывшемся окне свойств схемы исходного кода заполните следующие поля: 

     * «Код» — UsrTestChannelOmnichannelMessagingService;
     * «Заголовок» — «Сервис обмена сообщениями провайдера TestChannel».
  3. Реализуйте класс, содержащий код веб-сервиса обмена сообщениями, по аналогии с приведенным примером.


UsrTestChannelOmnichannelMessagingService.cs
      
```csharp
namespace BPMSoft.Configuration.Omnichannel.Messaging
{
    using System;
    using System.ServiceModel;
    using System.ServiceModel.Activation;
    using System.ServiceModel.Web;
    using BPMSoft.Common;
    using BPMSoft.Core;
    using BPMSoft.Core.DB;
    using BPMSoft.Web.Common.ServiceRouting;
    
    #region Class: UsrTestChannelOmnichannelMessagingService
    
    // Сервис, который отправляет и получает сообщения от API интеграции обмена сообщениями.
    [ServiceContract]
    [AspNetCompatibilityRequirements(RequirementsMode = AspNetCompatibilityRequirementsMode.Required)]
    [DefaultServiceRoute]
    public class TestChannelOmnichannelMessagingService : OmnichannelMessagingService
    {
        
        #region Constructors: Public
        
        public TestChannelOmnichannelMessagingService() : base()
        {
            }
        
        public TestChannelOmnichannelMessagingService(UserConnection userConnection) : base(userConnection)
        {
            }
        
        #endregion
        
        #region Methods: Private
        /// <summary>
        /// Метод, дописывающий в объект сообщения информацию о провайдере и очереди сообщений.
        /// </summary>
        /// <param name="message"></param>
        private void GetChannelAndQueueBySource(MessagingMessage message)
        {
            var channelSelect = new Select(UserConnection)
            .Top(1).Column("Id")
            .Column("ChatQueueId")
            .From("Channel")
            .Where("Source").IsEqual(Column.Parameter(message.Recipient))
            .And("IsActive").IsEqual(Column.Parameter(true)) as Select;
            channelSelect.ExecuteReader(reader => {
                    message.ChannelId = reader.GetColumnValue<Guid>("Id").ToString();
                    message.ChannelQueueId = reader.GetColumnValue<Guid>("ChatQueueId");
                    });
            }
        
        #endregion
        
        #region Methods: Public
        
        /// <summary>
        /// End-point получения сообщений из канала TestChannel.
        /// </summary>
        /// <param name="message">Входящее сообщение в формате UsrTestChannelIncomingMessage</param>
        [OperationContract]
        [WebInvoke(UriTemplate = "receive", Method = "POST", RequestFormat = WebMessageFormat.Json, BodyStyle = WebMessageBodyStyle.Bare, ResponseFormat = WebMessageFormat.Json)]
        public void ReceiveMessage(UsrTestChannelIncomingMessage message)
        {
            // Конвертация объекта сообщения в общий формат. 
            var messagingMessage = new MessagingMessage(UsrTestChannelIncomingMessageConverter.Convert(message));
            
            // Определение провайдера. 
            GetChannelAndQueueBySource(messagingMessage);
            
            /* Создайте новый чат, если открытый чат с этим клиентом не найден, или добавьте сообщение в существующий чат.
            Создайте контакт перед первым общением с клиентом и заполните его учетные данные или привяжите чат к существующему контакту. */
            
            InternalReceive(messagingMessage);
            }
        
        #endregion
        
        }
    
    #endregion
    
    }
```

    
    

  4. Примените внесенные изменения при помощи кнопки «Опубликовать».


## Реализовать класс типа сообщений для нового провайдера

Создайте класс «UsrTestChannelIncomingMessage», наследующий «UnifiedMessage», в который будут десериализоваться приходящие в веб-сервис объекты сообщений от провайдера. Для подробностей о формате входящих данных обратитесь к документации провайдера. 

## Реализовать конвертацию входящего сообщения в универсальный формат системы

Для использования функциональности BPMSoft связанной с работой с сообщениями, необходимо конвертировать входящие сообщения в общий тип сообщений «MessagingMessage». 

  1. В разделе «Управление конфигурацией» создайте схему исходного кода для реализации веб-сервиса при помощи кнопки «Добавить+» → «Исходный код».
  2. В открывшемся окне свойств схемы исходного кода заполните следующие поля: 

     * «Код» — UsrTestChannelIncomingMessageConverter;
     * «Заголовок» — «Конвертер сообщений типа TestChannelIncomingMessage».
  3. Реализуйте класс с методом «Convert», конвертирующий сообщения типа «UsrTestChannelIncomingMessage» в «MessagingMessage».


UsrTestChannelIncomingMessageConverter.cs
      
```csharp
namespace BPMSoft.Configuration.Omnichannel.Messaging
{
    using Newtonsoft.Json;
    using OmnichannelProviders.Domain.Entities;
    using System;
    using System.Collections.Generic;
    
    // Класс для сериализации входящих сообщений.
    class UsrTestChannelIncomingMessage
    {
        [JsonProperty("message")]
        public string Message { get; internal set; }
        [JsonProperty("recipient")]
        public string Recipient { get; internal set; }
        [JsonProperty("sender")]
        public string Sender { get; internal set; }
        [JsonProperty("timestamp")]
        public long Timestamp { get; internal set; }
        [JsonProperty("channel_id")]
        public string ChannelId { get; internal set; }
        }
    public static class UsrTestChannelIncomingMessageConverter
    {
        #region Methods: Public 
        /// <summary>
        /// Метод для конвертации входящего сообщения провайдера TestChannel в тип MessagingMessage.
        /// </summary>
        /// <param name="message"> Объект сообщения в формате провайдера TestChannel.</param>
        /// <returns>Объект сообщения конвертированный в обобщенный тип сообщений MessagingMessage.</returns>
        public static MessagingMessage Convert(TestChannelIncomingMessage message) {
            var messageType = MessageType.Text;
            var messageId = Guid.NewGuid();
            var result = new MessagingMessage {
                Id = messageId,
                Message = message.Message,
                // Получатель сообщения — идентификатор страницы, либо клиента, добавленный в систему в таблице Channel (поле Source). 
                Recipient = message.Recipient,
                // Идентификатор отправителя сообщения внутри мессенджера. Будет связан с контактом через таблицу развязки ContactIdentity. 
                Sender = message.Sender, 
                Timestamp = message.Timestamp,
                // Идентификатор канала внутри системы, поле MsgSettingsid из объекта. 
                ChannelId = message.ChannelId, 
                MessageDirection = MessageDirection.Incoming,
                MessageType = messageType,
                // Указывает на источник канала (сторонние разработчики). 
                Source = ChannelType.ThirdParty, 
                // Имя провайдера. В дальнейшем будет использоваться как идентификатор провайдера. 
                ChannelName = "TestChannel" 
                };
            if (messageType != MessageType.Text) {
                
                result.Attachments = new List<MessageAttachment>();
                foreach (var attachment in message.Attachments){
                    result.Attachments.Add(new MessageAttachment {
                            MessageId = messageId,
                            UploadUrl = attachment.UploadUrl,
                            FileType = attachment.FileType
                            });
                    }
                }
            return result;
            }
        
        #endregion
        
        }
    }
```

    
    

_**Примечание.** Блок **Attachments** заполняется в зависимости от формата доступа к файлам, который предоставляет мессенджер. В примере кода это ссылка для загрузки. Вы можете передать в сообщении **FileId** для последующего скачивания файла._

  4. Примените внесенные изменения в схему исходного кода при помощи кнопки «Опубликовать».


## Реализовать класс типа данных профиля для нового провайдера

Создайте класс «UsrTestChannelProfileData», наследующий «ProfileData», в который будут десериализоваться приходящие в веб сервис объекты с данными профиля от провайдера. Для подробностей о формате входящих данных обратитесь к документации провайдера. 

## Реализовать получение данных профиля пользователя

Чаще всего мессенджер обладает API для получения данных пользователей, которые отправляют сообщения. Для получения этих данных в BPMSoft необходимо создать класс-провайдер, реализующий интерфейс «IProfileDataProvider». 

  1. В разделе «Управление конфигурацией» создайте схему исходного кода для реализации веб-сервиса при помощи кнопки «Добавить +» → «Исходный код».
  2. В открывшемся окне свойств схемы исходного кода заполните следующие поля: 

     * «Код» — UsrTestChannelProfileDataProvider;
     * «Заголовок» — «Провайдер данных профиля канала TestChannel».
  3. Реализуйте класс «UsrTestChannelProfileDataProvider» по аналогии с приведенным ниже примером.


UsrTestChannelProfileDataProvider.cs
      
```csharp
namespace BPMSoft.Configuration.Omnichannel.Messaging
{
    using Newtonsoft.Json;
    using OmnichannelProviders.Domain.Entities;
    using OmnichannelProviders.Interfaces;
    using System.IO;
    using System.Net;
    using BPMSoft.Core;
    
    // Класс для сериализации данных профиля пользователя в объект тип ProfileData.
    public class UsrTestChannelProfileData : ProfileData
    {
        [JsonProperty("first_name")]
        public new string FirstName { get; set; }
        [JsonProperty("last_name")]
        public new string LastName { get; set; }
        }
    
    #region Class: UsrTestChannelProfileDataProvider
    
    // Позволяет получить данные профиля пользователя для провайдера TestChannel. 
    public class UsrTestChannelProfileDataProvider : IProfileDataProvider
    {
        #region Properties: Private 
        
        private readonly string _testChannelProviderApiUrl = "https://YourProviderApiUrl";
        #endregion
        
        #region Constructors: Public 
        
        // Конструктор класса.
        public UsrTestChannelProfileDataProvider(UserConnection userConnection)
        {
            }
        
        #endregion
        
        #region Methods: Public
        
        /// <summary>
        /// Получение данных профиля пользователя по Id для провайдера TestChannel.
        /// </summary>
        /// <param name="profileId">Идентификатор пользователя.</param>
        /// <param name="channelId">Идентификатор канала.</param>
        /// <returns>Возвращает объект ProfileData содержащий информацию о профиле пользователя.</returns>
        public ProfileData GetProfileDataByProfileId(string profileId, string channelId)
        {
            var requestUrl = string.Concat(_testChannelProviderApiUrl, profileId);
            var request = WebRequest.Create(requestUrl);
            try
            {
                using (var response = request.GetResponse())
                {
                    using (var stream = response.GetResponseStream())
                    {
                        using (var sr = new StreamReader(stream))
                        {
                            var testChannelProfile = JsonConvert.DeserializeObject<UsrTestChannelProfileData>(sr.ReadToEnd());
                            return testChannelProfile;
                            }
                        }
                    }
                }
            catch
            {
                return new ProfileData();
                }
            }
        #endregion
        }
    #endregion
    }
```

    
    

  4. Примените внесенные изменения в схему исходного кода при помощи кнопки «Опубликовать».


## Реализовать загрузку вложений

Для обработки принимаемых вложений (файлов, картинок, звуков и т. д.) необходимо создать класс-обработчик, реализующий интерфейс «IAttachmentsLoadWorker». 

  1. В разделе «Управление конфигурацией» создайте схему исходного кода для реализации веб-сервиса при помощи кнопки «Добавить+» → «Исходный код».
  2. В открывшемся окне свойств схемы исходного кода заполните следующие поля: 

     * «Код» — UsrTestChannelAttachmentLoadWorker;
     * «Заголовок» — «Обработчик вложений канала TestChannel».
  3. Реализуйте класс «UsrTestChannelAttachmentLoadWorker».


UsrTestChannelAttachmentLoadWorker.cs
      
```csharp
namespace BPMSoft.Configuration.Omnichannel.Messaging
{
    using OmnichannelProviders;
    using OmnichannelProviders.Domain.Entities;
    using OmnichannelProviders.MessageConverters;
    using BPMSoft.Core;
    
    #region Class: UsrTestChannelAttachmentLoadWorker
    
    // Класс обрабатывающий загрузку вложений из канала TestChannel
    public class UsrTestChannelAttachmentLoadWorker : IAttachmentsLoadWorker
    {
        
        #region Properties: Protected 
        
        protected UserConnection UserConnection;
        protected AttachmentsDownloader AttachmentsDownloader;
        
        #endregion
        
        #region Constructors: Public
        
        // Конструктор класса, требующий объект типа UserConnection для доступа к инициализации AttachmentsDownloader, взаимодействющего с базой данных.
        public UsrTestChannelAttachmentLoadWorker(UserConnection userConnection)
        {
            UserConnection = userConnection;
            AttachmentsDownloader = new AttachmentsDownloader(userConnection);
            }
        
        #endregion
        
        #region Methods: Public 
        
        /// <summary>
        /// Загрузка вложения.
        /// </summary>
        /// <param name="incomeAttachment">Вложение из сообщения.</param>
        /// <param name="message">Входящее сообщение.</param>
        public void Load(MessageAttachment incomeAttachment, UnifiedMessage message)
        {
            incomeAttachment.FileName = FileUtilities.GetFileNameFromUrl(incomeAttachment.UploadUrl);
            incomeAttachment.FileId = AttachmentsDownloader.Load(incomeAttachment);
            }
        
        #endregion
        }
    
    #endregion
    }
```

    
    

  4. Примените внесенные изменения в схему исходного кода при помощи кнопки «Опубликовать».


## Реализовать отправку сообщений

Для реализации отправки сообщений через новый канал необходимо создать класс-обработчик, реализующий интерфейс «IOutcomeMessageWorker». 

  1. В разделе «Управление конфигурацией» создайте схему исходного кода для реализации веб-сервиса при помощи кнопки «Добавить+» → «Исходный код».
  2. В открывшемся окне свойств схемы исходного кода заполните следующие поля: 

     * «Код» — UsrTestChannelOutcomeMessageWorker;
     * «Заголовок» — «Обработчик отправки сообщений для канала TestChannel».
  3. Реализуйте класс «UsrTestChannelOutcomeMessageWorker»,


UsrTestChannelOutcomeMessageWorker.cs
      
```csharp
namespace BPMSoft.Configuration.Omnichannel.Messaging
{
    using Newtonsoft.Json;
    using Newtonsoft.Json.Serialization;
    using OmnichannelProviders.Application.Http;
    using OmnichannelProviders.Domain.Entities;
    using OmnichannelProviders.MessageWorkers;
    using BPMSoft.Core;
    
    #region Class: UsrTestChannelOutcomeMessageWorker
    
    // Класс-обработчик отправки сообщений для провайдера TestChannel.
    public class UsrTestChannelOutcomeMessageWorker : IOutcomeMessageWorker
    {
        
        #region Properties: Protected 
        
        protected UserConnection UserConnection;
        private readonly string _testProviderApiUrl = "https://YourProviderApiUrl";
        
        #endregion
        
        #region Constructors: Public
        public UsrTestChannelOutcomeMessageWorker(UserConnection userConnection)
        {
            UserConnection = userConnection;
            }
        
        #endregion
        
        #region Methods: Public
        
        /// <summary>
        /// Позволяет отправить сообщения через провайдера TestChannel в обощенном формате сообщений UnifiedMessage.
        /// </summary>
        /// <param name="unifiedMessage">Сообщение в обобщенном формате сообщений UnifiedMessage.</param>
        /// <param name="success">Переменная с информацией о статусе отправки сообщения.</param>
        /// <returns></returns>
        public string SendMessage(UnifiedMessage unifiedMessage, out bool success)
        {
            var serializerSettings = new JsonSerializerSettings();
            serializerSettings.ContractResolver = new CamelCasePropertyNamesContractResolver();
            var json = JsonConvert.SerializeObject(unifiedMessage, serializerSettings);
            var requestUrl = string.Concat(_testProviderApiUrl, json);
            var result = new HttpRequestSender().PostAsync(requestUrl, json).Result;
            success = true;
            return result;
            }
        
        public string PassControlToPrimaryReceiver(UnifiedMessage message)
        {
            return string.Empty;
            }
        
        #endregion
        }
    
    #endregion
    }
```

    
    

  4. Примените внесенные изменения в схему исходного кода при помощи кнопки «Опубликовать».


## Выполнить связывание интерфейсов

Чтобы BPMSoft могла использовать вышеописанные классы при помощи базовой функциональности работы с каналами — «OmnichannelMessaging», необходимо создать класс, наследующий класс «AppEventListenerBase». 

  1. В разделе «Управление конфигурацией» создайте схему исходного кода для реализации веб-сервиса при помощи кнопки «Добавить+» → «Исходный код».
  2. В открывшемся окне свойств схемы исходного кода заполните следующие поля: 

     * «Код» — UsrTestChannelAppEventListener;
     * «Заголовок» — «Класс связи интерфейсов для провайдера TestChannel».
  3. Реализуйте класс «UsrTestChannelAppEventListener»,


UsrTestChannelAppEventListener.cs
      
```csharp
namespace BPMSoft.Configuration.Omnichannel.Messaging
{
    using Common;
    using Core;
    using OmnichannelProviders;
    using OmnichannelProviders.Interfaces;
    using OmnichannelProviders.MessageWorkers;
    using BPMSoft.Core.Factories;
    using Web.Common;
    
    #region Class : UsrTestChannelAppEventListener
    
    // Класс выполняющий предварительную обработку для корректной работы OmnichannelMessaging при старте приложения. 
    public class UsrTestChannelAppEventListener : AppEventListenerBase
    {
        #region Methods : Protected
        
        protected void BindInterfaces()
        {
            ClassFactory.Bind<IAttachmentsLoadWorker, UsrTestChannelAttachmentLoadWorker>("TestChannel");
            ClassFactory.Bind<IProfileDataProvider, UsrTestChannelProfileDataProvider>("TestChannel");
            ClassFactory.Bind<IOutcomeMessageWorker, UsrTestChannelOutcomeMessageWorker>("TestChannel");
            }
        
        #endregion
        
        #region Methods : Public
        
        /// <summary>
        /// Обработка старта приложения.
        /// </summary>
        /// <param name="context">Область событий приложения.</param>
        public override void OnAppStart(AppEventContext context)
        {
            base.OnAppStart(context);
            BindInterfaces();
            }
        #endregion
        }
    #endregion
    }
```

    
    

  4. Примените внесенные изменения в схему исходного кода при помощи кнопки «Опубликовать».


## Перезапустите приложение в IIS

Для применения изменений перезапустите приложение в IIS. 

## Связанные темы

- [API для работы с чатами](../chaty.md) — клиентское API чатов.
