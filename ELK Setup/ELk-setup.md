 
# 🚀 ELK Stack Setup (Elasticsearch + Logstash + Kibana)

🎥 Video Reference: [ELK Stack Setup Tutorial](https://youtu.be/n2HHAvpn6Jo)

The **ELK Stack** is a combination of three open-source tools used for log management and monitoring:  

- **Elasticsearch** → Stores and processes logs  
- **Logstash** → Collects application logs and pushes them to Elasticsearch  
- **Kibana** → Provides a UI to monitor and analyze logs  

---

## Step-1 : Download ELK Softwares

- [Elasticsearch](https://www.elastic.co/downloads/elasticsearch)  
- [Kibana](https://www.elastic.co/downloads/kibana)  
- [Logstash](https://www.elastic.co/downloads/logstash)  

Extract all the downloaded `.zip` files.  

---

## Step-2 : Run Elasticsearch

1. Update `elasticsearch.yml` → disable security settings.  
2. Start Elasticsearch:
   ```bash
   elasticsearch.bat
````

3. Verify Elasticsearch:
   👉 Open `http://localhost:9200/` in browser.

---

## Step-3 : Run Kibana

1. Update `kibana.yml` → configure `elasticsearch.url`.
2. Start Kibana:

   ```bash
   kibana.bat
   ```
3. Verify Kibana:
   👉 Open `http://localhost:5601/app/home`

---

## Step-4 : Generate Logs from Spring Boot Application

1. Run your Spring Boot application.
2. Ensure it generates a log file (`app.log`).

---

## Step-5 : Configure Logstash

Create a `logstash.conf` file:

```conf
input {
  file {
    path => "C:/Users/ashok/classes/22-JRTP/workspace/SpringBoot_REST_API/app.log"
    start_position => "beginning"
  }
}

output {
  elasticsearch {
    hosts => ["http://localhost:9200"]
  }
}
```

---

## Step-6 : Run Logstash

```bash
logstash -f logstash-sample.conf
```

Verify Logstash:
👉 Open `http://localhost:9600`

---

## Step-7 : Monitor Logs in Kibana

* Open **Kibana Dashboard** at:
  👉 `http://localhost:5601/app/home`
* Search and analyze application logs.

---

## ✅ Done!

You now have a working **ELK Stack** setup with:

* **Elasticsearch** → stores logs
* **Logstash** → ingests logs
* **Kibana** → visualizes logs 🎉

```

---
 