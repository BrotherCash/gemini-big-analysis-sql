# Big Analysis — JSON Schema

PostgreSQL-схема базы Big Analysis. Используется как контекст для SQL-ассистента. Чтобы расширить схему — дописывай новые объекты таблиц в массив `schema.tables`, сохраняя структуру существующих.

```json
{
  "schema": {
    "tables": [
      {
        "name": "big_analysis_clients",
        "description": "Описание таблицы 'big_analysis_clients'",
        "columns": [
          {
            "name": "client_id",
            "type": "int",
            "nullable": false,
            "auto_increment": true,
            "default": null,
            "description": "ID клиента",
            "is_primary_key": true
          },
          {
            "name": "created",
            "type": "timestamp",
            "nullable": false,
            "auto_increment": false,
            "default": null,
            "description": "Дата создания"
          },
          {
            "name": "first_name",
            "type": "varchar",
            "nullable": true,
            "auto_increment": false,
            "default": "NULL",
            "description": "Имя"
          },
          {
            "name": "gender",
            "type": "tinyint",
            "nullable": false,
            "auto_increment": false,
            "default": null,
            "description": "Пол, 1 - мужской, 2 - женский"
          },
          {
            "name": "birth_date",
            "type": "date",
            "nullable": true,
            "auto_increment": false,
            "default": "NULL",
            "description": "Дата рождения"
          },
          {
            "name": "filial_id",
            "type": "tinyint",
            "nullable": false,
            "auto_increment": false,
            "default": null,
            "description": "ID филиала",
            "foreign_key": {
              "table": "big_filial",
              "column": "filial_id"
            }
          },
          {
            "name": "region_id",
            "type": "tinyint",
            "nullable": false,
            "auto_increment": false,
            "default": null,
            "description": "ID региона",
            "foreign_key": {
              "table": "big_site_region",
              "column": "region_id"
            }
          }
        ]
      },
      {
        "name": "big_analysis_sites",
        "description": "Описание таблицы 'big_analysis_sites'",
        "columns": [
          {
            "name": "site_id",
            "type": "int",
            "nullable": false,
            "auto_increment": true,
            "description": "ID сайта",
            "is_primary_key": true
          },
          {
            "name": "client_id",
            "type": "int",
            "nullable": false,
            "description": "ID клиента"
          },
          {
            "name": "sale_id",
            "type": "smallint",
            "nullable": false,
            "description": "ID менеджера продаж (контакты)"
          },
          {
            "name": "site_type_id",
            "type": "int",
            "nullable": false,
            "description": "Тип сайта",
            "foreign_key": {
              "table": "big_site_type",
              "column": "site_type_id"
            }
          },
          {
            "name": "service_id",
            "type": "smallint",
            "nullable": false,
            "description": "Тарифный план сайта",
            "foreign_key": {
              "table": "big_services",
              "column": "service_id"
            }
          },
          {
            "name": "created",
            "type": "date",
            "nullable": true,
            "description": "Дата создания"
          },
          {
            "name": "first_paid_date",
            "type": "date",
            "nullable": true,
            "description": "Дата оплаты заказа на разработку"
          },
          {
            "name": "brief_done_date",
            "type": "date",
            "nullable": true,
            "description": "Дата заполнения брифа"
          },
          {
            "name": "content_date",
            "type": "date",
            "nullable": true,
            "description": "Дата наполнения сайта"
          },
          {
            "name": "domain_date",
            "type": "date",
            "nullable": true,
            "description": "Дата подключения постоянного домена"
          },
          {
            "name": "search_engine_date",
            "type": "date",
            "nullable": true,
            "description": "Дата добавления на индексацию"
          },
          {
            "name": "site_archived_date",
            "type": "date",
            "nullable": true,
            "description": "Дата архивации сайта"
          },
          {
            "name": "deleted",
            "type": "tinyint",
            "nullable": false,
            "default": "0",
            "description": "Флаг: удален ли сайт"
          }
        ]
      },
      {
        "name": "big_analysis_completed_site_briefs",
        "description": "Описание таблицы 'big_analysis_completed_site_briefs'",
        "columns": [
          {
            "name": "brief_id",
            "type": "int",
            "nullable": false,
            "description": "ID брифа",
            "is_primary_key": true
          },
          {
            "name": "site_id",
            "type": "int",
            "nullable": false,
            "description": "ID сайта"
          },
          {
            "name": "created",
            "type": "timestamp",
            "nullable": false,
            "description": "Дата создания брифа"
          },
          {
            "name": "completed",
            "type": "timestamp",
            "nullable": false,
            "description": "Дата заполнения брифа"
          },
          {
            "name": "template_id",
            "type": "smallint",
            "nullable": false,
            "description": "ID шаблона брифа, список"
          },
          {
            "name": "version_id",
            "type": "smallint",
            "nullable": false,
            "description": "ID версии шаблона брифа, список"
          },
          {
            "name": "body",
            "type": "mediumtext",
            "nullable": false,
            "description": "Ответы клиента на бриф"
          }
        ]
      },
      {
        "name": "big_analysis_context_clients",
        "description": "Описание таблицы 'big_analysis_context_clients'",
        "columns": [
          {
            "name": "client_id",
            "type": "int",
            "nullable": false,
            "description": "ID клиента",
            "is_primary_key": true
          },
          {
            "name": "yandex_balance",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Yandex баланс"
          },
          {
            "name": "google_balance",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Google баланс"
          },
          {
            "name": "lead_context",
            "type": "tinyint",
            "nullable": false,
            "description": "Наличие оплаченного заказа за услуги группы 'Реклама' (#25) за последние 30 дней."
          },
          {
            "name": "balance_replenishment",
            "type": "tinyint",
            "nullable": false,
            "description": "Наличие оплаченного заказа на пополнение баланса (#210, 554)"
          }
        ]
      },
      {
        "name": "big_analysis_hosting_periods",
        "description": "Описание таблицы 'big_analysis_hosting_periods'",
        "columns": [
          {
            "name": "period_id",
            "type": "int",
            "nullable": false,
            "description": "ID периода",
            "is_primary_key": true
          },
          {
            "name": "site_id",
            "type": "int",
            "nullable": false,
            "description": "ID сайта"
          },
          {
            "name": "order_id",
            "type": "int",
            "nullable": false,
            "description": "ID заказа"
          },
          {
            "name": "service_id",
            "type": "smallint",
            "nullable": false,
            "description": "ID услуги ref: big_services (service_id)",
            "foreign_key": {
              "table": "big_services",
              "column": "service_id"
            }
          },
          {
            "name": "period_start",
            "type": "date",
            "nullable": false,
            "description": "Начало периода"
          },
          {
            "name": "period_end",
            "type": "date",
            "nullable": false,
            "description": "Конец периода"
          }
        ]
      },
      {
        "name": "big_analysis_orders",
        "description": "Описание таблицы 'big_analysis_orders'",
        "columns": [
          {
            "name": "order_id",
            "type": "int",
            "nullable": false,
            "description": "ID заказа",
            "is_primary_key": true
          },
          {
            "name": "service_id",
            "type": "smallint",
            "nullable": false,
            "description": "ID услуги ref: big_services (service_id)",
            "foreign_key": {
              "table": "big_services",
              "column": "service_id"
            }
          },
          {
            "name": "order_agent_id",
            "type": "smallint",
            "nullable": false,
            "description": "ID сотрудника выписавшего заказ (контакты)"
          },
          {
            "name": "bill_name",
            "type": "varchar",
            "nullable": true,
            "description": "Название счета"
          },
          {
            "name": "bill_created",
            "type": "date",
            "nullable": true,
            "description": "Дата создания счета"
          },
          {
            "name": "bill_agent_id",
            "type": "smallint",
            "nullable": false,
            "description": "ID сотрудника выписавшего счет (контакты)"
          },
          {
            "name": "first_payment_date",
            "type": "date",
            "nullable": true,
            "description": "Дата первой оплаты"
          },
          {
            "name": "last_payment_date",
            "type": "date",
            "nullable": true,
            "description": "Дата последной оплаты"
          },
          {
            "name": "currency_id",
            "type": "tinyint",
            "nullable": false,
            "description": "ID валюты ref: big_currency (currency_id)",
            "foreign_key": {
              "table": "big_currency",
              "column": "currency_id"
            }
          },
          {
            "name": "price_per_unit",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Цена за единицу"
          },
          {
            "name": "paid_sum",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Оплачено"
          },
          {
            "name": "discount_sum",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Скидка"
          },
          {
            "name": "bonus_sum",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Бонусы"
          },
          {
            "name": "trusted_agent_id",
            "type": "smallint",
            "nullable": false,
            "default": "0",
            "description": "ID сотрудника выставившего гарантию оплаты (контакты)"
          },
          {
            "name": "trusted_date",
            "type": "date",
            "nullable": true,
            "description": "Дата выставления гарантии"
          },
          {
            "name": "amoun",
            "type": "tint",
            "nullable": false,
            "description": "Количество"
          },
          {
            "name": "gift_amount",
            "type": "int",
            "nullable": false,
            "description": "Количество в подарок"
          },
          {
            "name": "client_id",
            "type": "int",
            "nullable": false,
            "description": "ID клиента"
          },
          {
            "name": "site_id",
            "type": "int",
            "nullable": false,
            "description": "ID сайта"
          }
        ]
      },
      {
        "name": "big_analysis_payments",
        "description": "Описание таблицы 'big_analysis_payments'",
        "columns": [
          {
            "name": "doc_id",
            "type": "int",
            "nullable": false,
            "description": "ID платежки",
            "is_primary_key": true
          },
          {
            "name": "order_id",
            "type": "int",
            "nullable": false,
            "description": "ID заказа",
            "is_primary_key": true
          },
          {
            "name": "bill_id",
            "type": "int",
            "nullable": false,
            "description": "ID счета",
            "is_primary_key": true
          },
          {
            "name": "sum",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Сумма"
          },
          {
            "name": "doc_date",
            "type": "date",
            "nullable": true,
            "description": "Дата платежа"
          },
          {
            "name": "currency_id",
            "type": "tinyint",
            "nullable": false,
            "description": "ID валюты ref: big_currency (currency_id)",
            "foreign_key": {
              "table": "big_currency",
              "column": "currency_id"
            }
          },
          {
            "name": "service_id",
            "type": "smallint",
            "nullable": false,
            "description": "ID услуги ref: big_services (service_id)",
            "foreign_key": {
              "table": "big_services",
              "column": "service_id"
            }
          },
          {
            "name": "trend_group_id",
            "type": "smallint",
            "nullable": false,
            "description": "ID направления (список)"
          },
          {
            "name": "wallet_id",
            "type": "smallint",
            "nullable": false,
            "description": "ID кошелька (список)"
          },
          {
            "name": "bill_type_id",
            "type": "smallint",
            "nullable": false,
            "description": "Тип счета"
          },
          {
            "name": "client_id",
            "type": "int",
            "nullable": false,
            "description": "ID клиента"
          },
          {
            "name": "system_type_id",
            "type": "smallint",
            "nullable": false,
            "description": "Тип платёжной системы на сервере PS"
          },
          {
            "name": "ps_account_id",
            "type": "int",
            "nullable": true,
            "description": "Аккаунт пользователя на сервере PS"
          }
        ]
      },
      {
        "name": "big_new_requests",
        "description": "Описание таблицы 'big_new_requests'",
        "columns": [
          {
            "name": "post_id",
            "type": "int",
            "nullable": false,
            "description": "Номер заказной заявки",
            "is_primary_key": true
          },
          {
            "name": "object_type_id",
            "type": "tinyint",
            "nullable": false,
            "description": "Тип объекта ref: big_object_type (object_type_id)",
            "foreign_key": {
              "table": "big_object_type",
              "column": "object_type_id"
            }
          },
          {
            "name": "object_id",
            "type": "int",
            "nullable": false,
            "description": "ID объекта"
          },
          {
            "name": "site_id",
            "type": "int",
            "nullable": false,
            "description": "ID сайта"
          },
          {
            "name": "reglament_id",
            "type": "int",
            "nullable": false,
            "description": "ID регламента"
          },
          {
            "name": "post_date",
            "type": "timestamp",
            "nullable": false,
            "description": "Дата создания заявки"
          },
          {
            "name": "type_id",
            "type": "smallint",
            "nullable": false,
            "description": "Тип заявки [0 - staff; 13 - onicon; 14 - S3 обычная форма; 55 - S3 форма v2]"
          },
          {
            "name": "anketa_id",
            "type": "int",
            "nullable": false,
            "description": "ID анкеты, список"
          },
          {
            "name": "anketa_category_id",
            "type": "int",
            "nullable": false,
            "description": "ID категории, список"
          },
          {
            "name": "agent_id",
            "type": "smallint",
            "nullable": false,
            "description": "Исполнитель заявки, (контакты)"
          },
          {
            "name": "creator_id",
            "type": "smallint",
            "nullable": false,
            "description": "Сотрудник создавший заявку, (контакты)"
          },
          {
            "name": "assign_date",
            "type": "timestamp",
            "nullable": true,
            "description": "Дата назначения"
          },
          {
            "name": "department_id",
            "type": "smallint",
            "nullable": false,
            "description": "Отдел заявки, (список)"
          },
          {
            "name": "paid",
            "type": "tinyint",
            "nullable": false,
            "description": "Статус оплаты"
          },
          {
            "name": "client_id",
            "type": "int",
            "nullable": false,
            "description": "ID клиента"
          },
          {
            "name": "status_id",
            "type": "tinyint",
            "nullable": false,
            "description": "Статус заявки, (список указан в фильтре)"
          },
          {
            "name": "label_id",
            "type": "int",
            "nullable": false,
            "description": "Метка с которой закрыта заявка, (список)"
          },
          {
            "name": "bill_sum",
            "type": "decimal",
            "nullable": true,
            "description": "Сумма счета"
          },
          {
            "name": "paid_sum",
            "type": "decimal",
            "nullable": true,
            "description": "Сумма оплаты"
          },
          {
            "name": "company_orientation_id",
            "type": "int",
            "nullable": false,
            "description": "Тематика ref: big_company_orientation (company_orientation_id)",
            "foreign_key": {
              "table": "big_company_orientation",
              "column": "company_orientation_id"
            }
          },
          {
            "name": "order_total_sum",
            "type": "decimal",
            "nullable": true,
            "description": "Сумма заказа"
          },
          {
            "name": "order_currency_id",
            "type": "tinyint",
            "nullable": true,
            "description": "Валюта заказа ref: big_currency (currency_id)",
            "foreign_key": {
              "table": "big_currency",
              "column": "currency_id"
            }
          },
          {
            "name": "is_order_paid",
            "type": "tinyint",
            "nullable": false,
            "description": "Оплачен ли заказ"
          },
          {
            "name": "dealer_id",
            "type": "int",
            "nullable": false,
            "description": "Номер партнера"
          }
        ]
      },
      {
        "name": "big_analysis_site_visits",
        "description": "Описание таблицы 'big_analysis_site_visits'",
        "columns": [
          {
            "name": "visit_id",
            "type": "int",
            "nullable": false,
            "description": "ID визита",
            "is_primary_key": true
          },
          {
            "name": "date",
            "type": "timestamp",
            "nullable": false,
            "description": "Дата посещения"
          },
          {
            "name": "type_id",
            "type": "tinyint",
            "nullable": false,
            "description": "0 - клиент, 1 - сотрудник"
          },
          {
            "name": "site_id",
            "type": "int",
            "nullable": false,
            "description": "ID сайта"
          }
        ]
      },
      {
        "name": "big_flag_attached",
        "description": "Описание таблицы 'big_flag_attached'",
        "columns": [
          {
            "name": "site_id",
            "type": "int",
            "nullable": false,
            "default": "0",
            "description": "ID сайта",
            "is_primary_key": true
          },
          {
            "name": "flag_id",
            "type": "smallint",
            "nullable": false,
            "default": "0",
            "description": "ID флага прикрепленного к сайту ref: big_site_flags (flag_id)",
            "foreign_key": {
              "table": "big_site_flags",
              "column": "flag_id"
            },
            "is_primary_key": true
          },
          {
            "name": "created",
            "type": "timestamp",
            "nullable": false,
            "default": "CURRENT_TIMESTAMP",
            "description": "Дата прикрепления флага к сайту"
          },
          {
            "name": "agent_id",
            "type": "smallint",
            "nullable": false,
            "default": "0",
            "description": "Сотрудник, прикрепившего флаг к сайту, (контакты)"
          }
        ]
      },
      {
        "name": "big_order_ids",
        "description": "Описание таблицы 'big_order_ids'",
        "columns": [
          {
            "name": "order_id",
            "type": "int",
            "nullable": false,
            "default": "0",
            "description": "ID заказа",
            "is_primary_key": true
          },
          {
            "name": "job_id",
            "type": "smallint",
            "nullable": false,
            "default": "0",
            "description": null,
            "is_primary_key": true
          },
          {
            "name": "object_id",
            "type": "int",
            "nullable": false,
            "default": "0",
            "description": "ID объекта"
          },
          {
            "name": "object_type_id",
            "type": "tinyint",
            "nullable": false,
            "default": "0",
            "description": "Тип объекта ref: big_object_type (object_type_id)",
            "foreign_key": {
              "table": "big_object_type",
              "column": "object_type_id"
            }
          },
          {
            "name": "agent_id",
            "type": "smallint",
            "nullable": false,
            "default": "0",
            "description": "Сотрудник, выписавший заказ (контакты)"
          },
          {
            "name": "created",
            "type": "timestamp",
            "nullable": false,
            "default": "CURRENT_TIMESTAMP",
            "description": "Дата прикрепления объекта к заказу"
          },
          {
            "name": "alt_job_id",
            "type": "smallint",
            "nullable": false,
            "default": "0",
            "description": null
          }
        ]
      },
      {
        "name": "big_orders",
        "description": "Описание таблицы 'big_orders'",
        "columns": [
          {
            "name": "order_id",
            "type": "int",
            "nullable": false,
            "description": "ID заказа",
            "is_primary_key": true
          },
          {
            "name": "service_id",
            "type": "smallint",
            "nullable": false,
            "default": "0",
            "description": "ID услуги ref: big_services (service_id)",
            "foreign_key": {
              "table": "big_services",
              "column": "service_id"
            }
          },
          {
            "name": "service_version_id",
            "type": "smallint",
            "nullable": false,
            "default": "0",
            "description": "ID версии услуги"
          },
          {
            "name": "agent_id",
            "type": "smallint",
            "nullable": false,
            "default": "0",
            "description": "Сотрудник, выписавший заказ (контакты)"
          },
          {
            "name": "created",
            "type": "timestamp",
            "nullable": false,
            "default": "CURRENT_TIMESTAMP",
            "description": "Дата выписки заказа"
          },
          {
            "name": "service_start_date",
            "type": "date",
            "nullable": true,
            "default": "NULL",
            "description": "Дата фактического начала предоставления сервиса"
          },
          {
            "name": "contract_id",
            "type": "int",
            "nullable": false,
            "default": "0",
            "description": "ID договора"
          },
          {
            "name": "parent_contract_id",
            "type": "int",
            "nullable": false,
            "default": "0",
            "description": "ID родительского договора"
          },
          {
            "name": "price_per_unit",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Цена за единицу"
          },
          {
            "name": "currency_id",
            "type": "tinyint",
            "nullable": false,
            "default": "0",
            "description": "Валюта заказа ref: big_currency (currency_id)",
            "foreign_key": {
              "table": "big_currency",
              "column": "currency_id"
            }
          },
          {
            "name": "amount",
            "type": "int",
            "nullable": false,
            "default": "0",
            "description": "Количество единиц"
          },
          {
            "name": "total_sum",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Общая сумма заказа"
          },
          {
            "name": "paid_sum",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Оплачено"
          },
          {
            "name": "discount_sum",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Сумма скидки"
          },
          {
            "name": "bonus_sum",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Сумма бонусов"
          },
          {
            "name": "deleted",
            "type": "tinyint",
            "nullable": false,
            "default": "0",
            "description": "Признак удаления"
          },
          {
            "name": "attached_sum",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": null
          },
          {
            "name": "old_unit_id",
            "type": "int",
            "nullable": false,
            "default": "0",
            "description": null
          },
          {
            "name": "disable_discount",
            "type": "tinyint",
            "nullable": false,
            "default": "0",
            "description": "Отключена ли скидка"
          },
          {
            "name": "doer_id",
            "type": "smallint",
            "nullable": false,
            "default": "0",
            "description": "(контакты)"
          },
          {
            "name": "old_group_id",
            "type": "int",
            "nullable": false,
            "default": "0",
            "description": null
          },
          {
            "name": "trusted_agent_id",
            "type": "smallint",
            "nullable": false,
            "default": "0",
            "description": "Cотрудник, выставивший гарантию оплаты (контакты)"
          },
          {
            "name": "trusted_date",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "Дата выставления гарантии"
          },
          {
            "name": "creator_client_id",
            "type": "int",
            "nullable": false,
            "default": "0",
            "description": "ID клиента создавшего заказ"
          },
          {
            "name": "dispatcher_skipped",
            "type": "tinyint",
            "nullable": false,
            "default": "0",
            "description": null
          },
          {
            "name": "dispatcher_deferred",
            "type": "tinyint",
            "nullable": false,
            "default": "1",
            "description": null
          },
          {
            "name": "do_change_service",
            "type": "tinyint",
            "nullable": false,
            "default": "0",
            "description": null
          }
        ]
      },
      {
        "name": "big_paydoc_order_attached",
        "description": "Описание таблицы 'big_paydoc_order_attached'",
        "columns": [
          {
            "name": "doc_id",
            "type": "int",
            "nullable": false,
            "description": "ID платежки",
            "is_primary_key": true
          },
          {
            "name": "order_id",
            "type": "int",
            "nullable": false,
            "description": "ID заказа",
            "is_primary_key": true
          },
          {
            "name": "sum",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Сумма платежа"
          },
          {
            "name": "bill_id",
            "type": "int",
            "nullable": false,
            "description": "ID счета",
            "is_primary_key": true
          },
          {
            "name": "attach_date",
            "type": "date",
            "nullable": true,
            "default": "NULL",
            "description": "Дата прикрепления"
          },
          {
            "name": "attach_time",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "То же самое, что и attach_date, но с указанием времени"
          }
        ]
      },
      {
        "name": "big_paydoc",
        "description": "Описание таблицы 'big_paydoc'",
        "columns": [
          {
            "name": "doc_id",
            "type": "int",
            "nullable": false,
            "description": "ID платежки",
            "is_primary_key": true
          },
          {
            "name": "doc_date",
            "type": "date",
            "nullable": true,
            "default": "NULL",
            "description": "Дата платежки"
          },
          {
            "name": "doc_pldate",
            "type": "date",
            "nullable": true,
            "default": "NULL",
            "description": "Дата платежного документа"
          },
          {
            "name": "sum1",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Сумма платежа"
          },
          {
            "name": "wallet_id",
            "type": "smallint",
            "nullable": false,
            "default": "1",
            "description": "ID кошелька (список)"
          },
          {
            "name": "original_sum",
            "type": "decimal",
            "nullable": false,
            "default": "0.00",
            "description": "Сумма оплаты в валюте кошелька (если не указана, считается равной сумме платежа)"
          }
        ]
      },
      {
        "name": "big_sites",
        "description": "Описание таблицы 'big_sites'",
        "columns": [
          {
            "name": "site_id",
            "type": "int",
            "nullable": false,
            "description": "ID сайта",
            "is_primary_key": true
          },
          {
            "name": "service_id",
            "type": "smallint",
            "nullable": false,
            "description": "ID услуги ref: big_services (service_id)",
            "foreign_key": {
              "table": "big_services",
              "column": "service_id"
            }
          },
          {
            "name": "company_orientation_id",
            "type": "int",
            "nullable": false,
            "description": "Тематика ref: big_company_orientation (company_orientation_id)",
            "foreign_key": {
              "table": "big_company_orientation",
              "column": "company_orientation_id"
            }
          },
          {
            "name": "filial_id",
            "type": "tinyint",
            "nullable": false,
            "description": "ID филиала ref: big_filial (filial_id)",
            "foreign_key": {
              "table": "big_filial",
              "column": "filial_id"
            }
          },
          {
            "name": "region_id",
            "type": "int",
            "nullable": false,
            "description": "ID региона ref: big_site_region (region_id)",
            "foreign_key": {
              "table": "big_site_region",
              "column": "region_id"
            }
          },
          {
            "name": "site_type_id",
            "type": "int",
            "nullable": false,
            "description": "ID типа сайта ref: big_site_type (site_type_id)",
            "foreign_key": {
              "table": "big_site_type",
              "column": "site_type_id"
            }
          },
          {
            "name": "ns",
            "type": "tinyint",
            "nullable": false,
            "description": "Наши NS?"
          },
          {
            "name": "mx",
            "type": "tinyint",
            "nullable": false,
            "description": "Наши MX?"
          },
          {
            "name": "designer_id",
            "type": "smallint",
            "nullable": false,
            "description": "Дизайнер, (контакты)"
          },
          {
            "name": "client_id",
            "type": "int",
            "nullable": false,
            "description": "ID клиента"
          },
          {
            "name": "segment_id",
            "type": "tinyint",
            "nullable": false,
            "description": "ABC сегмент: K0=0, KCC=1, KCA=2, KCB=3, KBC=4, KBB=5, KBA=6, KAC=7, KAB=8, KAA=9, CCC=20, CCB=21, CCA=22, CBC=23, CBB=24, CBA=25, CAC=26, CAB=27, CAA=28, BCC=40, BCB=41, BCA=42, BBC=43, BBB=44, BBA=45, BAC=46, BAB=47, BAA=48, ACC=60, ACB=61, ACA=62, ABC=63, ABB=64, ABA=65, AAC=66, AAB=67, AAA=68"
          },
          {
            "name": "service_version_id",
            "type": "int",
            "nullable": false,
            "description": "ID версии услуги"
          },
          {
            "name": "server_id",
            "type": "tinyint",
            "nullable": false,
            "description": "ID сервера: 1...22"
          },
          {
            "name": "deleted",
            "type": "tinyint",
            "nullable": false,
            "description": "Удален или нет"
          },
          {
            "name": "paid",
            "type": "tinyint",
            "nullable": false,
            "description": "0 - не оплачен, 1 - оплата, 2 - гарантия оплаты"
          },
          {
            "name": "brief_done",
            "type": "tinyint",
            "nullable": false,
            "description": "Заполнен ли бриф на разработку"
          },
          {
            "name": "brief_done_date",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "Дата заполнения брифа на разработку"
          },
          {
            "name": "brief_created_date",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "Дата создания брифа на разработку"
          },
          {
            "name": "brief_template_id",
            "type": "smallint",
            "nullable": false,
            "description": "Шаблона брифа на разработку, список"
          },
          {
            "name": "sales_id",
            "type": "smallint",
            "nullable": false,
            "description": "Менеджер до оплаты (контакты)"
          },
          {
            "name": "bill_date",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "Дата выписка заказа на разработку"
          },
          {
            "name": "bill_pay_date",
            "type": "date",
            "nullable": true,
            "default": "NULL",
            "description": "Дата первой оплаты заказа на разработку"
          },
          {
            "name": "request_id",
            "type": "int",
            "nullable": false,
            "description": "Номер заказной заявки"
          },
          {
            "name": "materials_uploaded",
            "type": "tinyint",
            "nullable": false,
            "description": "Загружены ли материалы по сайту?"
          },
          {
            "name": "materials_date",
            "type": "date",
            "nullable": true,
            "default": "NULL",
            "description": "Дата загрузки материалов по сайту"
          },
          {
            "name": "pm_id",
            "type": "smallint",
            "nullable": false,
            "description": "Менеджер после оплаты (контакты)"
          },
          {
            "name": "se_registered",
            "type": "tinyint",
            "nullable": false,
            "description": "Зарегистрирован ли в ПС"
          },
          {
            "name": "se_registered_date",
            "type": "date",
            "nullable": true,
            "default": "NULL",
            "description": "Дата регистрации в ПС"
          },
          {
            "name": "domain_done",
            "type": "tinyint",
            "nullable": false,
            "description": "Подключен ли постоянный домен"
          },
          {
            "name": "domain_first_date",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "Дата первого подключения постоянного домена"
          },
          {
            "name": "freeze",
            "type": "tinyint",
            "nullable": false,
            "description": "Если у сайте нет флага наполнен, то сайт заморожен"
          },
          {
            "name": "freeze_date",
            "type": "date",
            "nullable": true,
            "default": "NULL",
            "description": "Здесь указывается дата последней оплаты за разработку заказа + 2 месяца, если параметр freeze равно 1"
          },
          {
            "name": "hosting1_paid",
            "type": "tinyint",
            "nullable": false,
            "description": "Оплачен ли первый хостинг"
          },
          {
            "name": "hosting1_date",
            "type": "date",
            "nullable": true,
            "default": "NULL",
            "description": "Дата оплаты первого хостинга"
          },
          {
            "name": "hosting_service_id",
            "type": "int",
            "nullable": false,
            "description": "Услуга продления хостинга ref: big_services (service_id)",
            "foreign_key": {
              "table": "big_services",
              "column": "service_id"
            }
          },
          {
            "name": "hosting_till",
            "type": "date",
            "nullable": true,
            "default": "NULL",
            "description": "Дата оплачен до"
          },
          {
            "name": "hosting2_paid",
            "type": "tinyint",
            "nullable": false,
            "description": "Оплачен ли первый хостинг"
          },
          {
            "name": "hosting2_service_id",
            "type": "int",
            "nullable": false,
            "description": "ID услуги хостинга ref: big_services (service_id)",
            "foreign_key": {
              "table": "big_services",
              "column": "service_id"
            }
          },
          {
            "name": "hosting2_till",
            "type": "date",
            "nullable": true,
            "default": "NULL",
            "description": "Дата оплачен до"
          },
          {
            "name": "audit1_done",
            "type": "tinyint",
            "nullable": false,
            "description": "Заполнен ли аудит из группы 'Аудит сайта'"
          },
          {
            "name": "audit1_sent",
            "type": "tinyint",
            "nullable": false,
            "description": "Отправлено ли КП по аудиту из группы 'Первый Аудит (запущенные сайты)'"
          },
          {
            "name": "audit1_opened",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "Дата открытия КП по аудиту из группы 'Первый Аудит (запущенные сайты)'"
          },
          {
            "name": "audit1_sent_date",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "Дата отправки КП по аудиту из группы 'Первый Аудит (запущенные сайты)'"
          },
          {
            "name": "audit2_done",
            "type": "tinyint",
            "nullable": false,
            "description": "Заполнен ли аудит из групп 'Новый Бизнес, Новый ИМ, Новый ЛП'"
          },
          {
            "name": "audit2_sent",
            "type": "tinyint",
            "nullable": false,
            "description": "Отправлено ли КП по аудиту из групп 'Новый Бизнес, Новый ИМ, Новый ЛП'"
          },
          {
            "name": "audit2_opened",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "Дата открытия КП по аудиту из групп 'Новый Бизнес, Новый ИМ, Новый ЛП'"
          },
          {
            "name": "audit2_sent_date",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "Дата отправки КП по аудиту из групп 'Новый Бизнес, Новый ИМ, Новый ЛП'"
          },
          {
            "name": "audit3_done",
            "type": "tinyint",
            "nullable": false,
            "description": "Заполнен ли аудит из группы '3 аудит'"
          },
          {
            "name": "audit3_sent",
            "type": "tinyint",
            "nullable": false,
            "description": "Отправлено ли КП по аудиту из группы '3 аудит'"
          },
          {
            "name": "audit3_opened",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "Дата открытия КП по аудиту из группы '3 аудит'"
          },
          {
            "name": "audit3_sent_date",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "Дата отправки КП по аудиту из группы '3 аудит'"
          },
          {
            "name": "nps_last",
            "type": "tinyint",
            "nullable": true,
            "default": "NULL",
            "description": "Последняя оценка NPS"
          },
          {
            "name": "nps_avg",
            "type": "decimal",
            "nullable": true,
            "default": "NULL",
            "description": "Средняя оценка NPS"
          },
          {
            "name": "nps_last_date",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "Дата последней оценки NPS"
          },
          {
            "name": "client_last_entrance_date",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "Дата последнего входа в кабинет"
          },
          {
            "name": "site_visits",
            "type": "int",
            "nullable": false,
            "default": "0",
            "description": "Количество посещений сайта"
          }
        ]
      },
      {
        "name": "big_site_hosting_periods",
        "description": "Описание таблицы 'big_site_hosting_periods'",
        "columns": [
          {
            "name": "period_id",
            "type": "int",
            "nullable": false,
            "auto_increment": true,
            "description": "ID периода",
            "is_primary_key": true
          },
          {
            "name": "site_id",
            "type": "int",
            "nullable": false,
            "description": "ID сайта",
            "is_index": true
          },
          {
            "name": "service_id",
            "type": "smallint",
            "nullable": false,
            "description": "ID услуги"
          },
          {
            "name": "date_to",
            "type": "date",
            "nullable": true,
            "default": "NULL",
            "description": "Дата окончания периода (включительно)"
          }
        ]
      },
      {
        "name": "big_services",
        "description": "Описание таблицы 'big_services' (Справочник услуг)",
        "columns": [
          {
            "name": "service_id",
            "type": "smallint",
            "nullable": false,
            "auto_increment": true,
            "description": "ID услуги",
            "is_primary_key": true
          },
          {
            "name": "group_id",
            "type": "tinyint",
            "nullable": false,
            "default": "0",
            "description": "Группа услуг"
          },
          {
            "name": "name",
            "type": "varchar",
            "nullable": false,
            "default": "",
            "description": "Название услуги"
          },
          {
            "name": "deleted",
            "type": "tinyint",
            "nullable": false,
            "default": "0",
            "description": "Флаг: удалена ли услуга"
          },
          {
            "name": "service_type",
            "type": "enum",
            "nullable": false,
            "default": "none",
            "description": "Вид сервиса услуги"
          },
          {
            "name": "created",
            "type": "timestamp",
            "nullable": false,
            "default": "CURRENT_TIMESTAMP",
            "description": "Дата создания"
          }
        ]
      },
      {
        "name": "big_site_region",
        "description": "Описание таблицы 'big_site_region' (Справочник регионов)",
        "columns": [
          {
            "name": "region_id",
            "type": "int",
            "nullable": false,
            "auto_increment": true,
            "description": "ID региона",
            "is_primary_key": true
          },
          {
            "name": "region_name",
            "type": "varchar",
            "nullable": false,
            "default": "",
            "description": "Название региона"
          },
          {
            "name": "filial_id",
            "type": "tinyint",
            "nullable": false,
            "description": "ID филиала ref: big_filial (filial_id)",
            "foreign_key": {
              "table": "big_filial",
              "column": "filial_id"
            }
          }
        ]
      },
      {
        "name": "big_site_flags",
        "description": "Описание таблицы 'big_site_flags' (Справочник флагов)",
        "columns": [
          {
            "name": "flag_id",
            "type": "smallint",
            "nullable": false,
            "auto_increment": true,
            "description": "ID флага",
            "is_primary_key": true
          },
          {
            "name": "flag_name",
            "type": "varchar",
            "nullable": false,
            "default": "",
            "description": "Название флага"
          },
          {
            "name": "created",
            "type": "timestamp",
            "nullable": true,
            "default": "NULL",
            "description": "Дата создания"
          },
          {
            "name": "deleted",
            "type": "tinyint",
            "nullable": false,
            "default": "0",
            "description": "Флаг: удален ли флаг"
          },
          {
            "name": "flag_group_id",
            "type": "tinyint",
            "nullable": false,
            "default": "0",
            "description": "Группа флагов"
          }
        ]
      },
      {
        "name": "big_site_type",
        "description": "Описание таблицы 'big_site_type' (Справочник типов сайтов)",
        "columns": [
          {
            "name": "site_type_id",
            "type": "int",
            "nullable": false,
            "auto_increment": true,
            "description": "ID типа сайта",
            "is_primary_key": true
          },
          {
            "name": "type_name",
            "type": "varchar",
            "nullable": false,
            "default": "",
            "description": "Название типа сайта"
          }
        ]
      },
      {
        "name": "big_company_orientation",
        "description": "Описание таблицы 'big_company_orientation' (Справочник тематик)",
        "columns": [
          {
            "name": "company_orientation_id",
            "type": "int",
            "nullable": false,
            "description": "ID тематики",
            "is_primary_key": true
          },
          {
            "name": "parent_id",
            "type": "smallint",
            "nullable": false,
            "default": "0",
            "description": "ID родительской тематики"
          },
          {
            "name": "name",
            "type": "varchar",
            "nullable": false,
            "description": "Название тематики"
          }
        ]
      },
      {
        "name": "big_filial",
        "description": "Описание таблицы 'big_filial' (Справочник филиалов)",
        "columns": [
          {
            "name": "filial_id",
            "type": "tinyint",
            "nullable": false,
            "description": "ID филиала",
            "is_primary_key": true
          },
          {
            "name": "name",
            "type": "varchar",
            "nullable": false,
            "default": "",
            "description": "Название филиала"
          }
        ]
      },
      {
        "name": "big_currency",
        "description": "Описание таблицы 'big_currency' (Справочник валют)",
        "columns": [
          {
            "name": "currency_id",
            "type": "tinyint",
            "nullable": false,
            "description": "ID валюты",
            "is_primary_key": true
          },
          {
            "name": "currency_name",
            "type": "varchar",
            "nullable": false,
            "default": "",
            "description": "Название валюты"
          }
        ]
      },
      {
        "name": "big_object_type",
        "description": "Описание таблицы 'big_object_type' (Справочник типов объектов)",
        "columns": [
          {
            "name": "object_type_id",
            "type": "tinyint",
            "nullable": false,
            "description": "ID типа объекта",
            "is_primary_key": true
          },
          {
            "name": "name",
            "type": "varchar",
            "nullable": false,
            "default": "",
            "description": "Название типа объекта"
          }
        ]
      }
    ]
  }
}
```
