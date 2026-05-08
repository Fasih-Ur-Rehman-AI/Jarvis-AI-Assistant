import speech_recognition as sr
import pyttsx3
import datetime
import webbrowser
import time
import sys
try:
    engine = pyttsx3.init('sapi5')
    voices = engine.getProperty('voices')
    engine.setProperty('voice', voices[0].id)
    engine.setProperty('rate', 180)
except Exception as e:
    print(f"Engine Error: {e}")
    sys.exit()

def speak(text):
    print(f"Jarvis: {text}")
    engine.say(text)
    engine.runAndWait()

def listen():
    r = sr.Recognizer()
    with sr.Microphone() as source:
        # Background noise adjust karne k liye pause
        r.pause_threshold = 1 
        r.adjust_for_ambient_noise(source, duration=0.5)
        print("\n[Monitoring...]")
        audio = r.listen(source)

    try:
        statement = r.recognize_google(audio)
        return statement.lower()
    except:
        return ""
while True:
    wake_word = listen()

    if "jarvis" in wake_word:
        speak("Yes Sir, how can I help you?")
        command = listen()
        print(f"Command received: {command}")

        if command == "":
            speak("I didn't catch that. Back to standby.")
            continue

        if "time" in command:
            current_time = datetime.datetime.now().strftime("%I:%M %p")
            speak(f"Sir, the time is {current_time}")

        elif "date" in command:
            today = datetime.datetime.now().strftime("%B %d, %Y")
            speak(f"Today is {today}")

        elif "open youtube" in command:
            speak("Opening YouTube...")
            webbrowser.open("https://www.youtube.com")

        elif "open google" in command:
            speak("Opening Google...")
            webbrowser.open("https://www.google.com")

        elif "google search" in command:
            speak("What should I search for?")
            query = listen()
            if query:
                speak(f"Searching for {query}")
                webbrowser.open(f"https://www.google.com/search?q={query}")

        elif "hello" in command:
            speak("Hello Sir! Ready for work.")

        elif "stop" in command or "exit" in command:
            speak("Going offline. Goodbye!")
            break
        
        else:
            speak("I am not sure about that. Standby mode active.")
            
    time.sleep(0.1)
