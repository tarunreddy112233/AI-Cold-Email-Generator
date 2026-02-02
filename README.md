# 📧 Cold Mail Generator
Developed a cold email automation tool for service-based companies using Groq, LangChain, and Streamlit that accepts a company’s careers page URL, extracts job listings, and generates highly personalized outreach emails by matching job requirements with relevant portfolio links retrieved from a vector database.

**Imagine a scenario:**

Apple is seeking to hire a Principal Software Engineer and is investing significant time and resources in recruitment, onboarding, and training. Our software development company can offer a more efficient alternative by providing a highly skilled, dedicated Software Development Engineer to fulfill Apple’s technical needs. Accordingly, our Business Development Executive will initiate contact with Apple through a targeted cold email.

![img.png](imgs/img.png)

## Architecture Diagram
![img.png](imgs/architecture.png)

## Set-up
1. First need to get an API_KEY from here: https://console.groq.com/keys. Inside `app/.env` update the value of `GROQ_API_KEY` with the API_KEY you created. 


2. Then install the dependencies using:
    ```commandline
     pip install -r requirements.txt
    ```
   
3. Run the streamlit app:
   ```commandline
   streamlit run app/main.py
   ```
   