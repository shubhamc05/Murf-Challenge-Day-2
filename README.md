Project Title: # AI Voice Agents Challenge | Day 2: Coffee Shop Barista Agent

Overview: A 1-2 sentence description of the agent's function.

Key Features:

Implements a conversational barista persona.

Uses Murf Falcon TTS for lightning-fast speech.

Handles multi-step logic for taking a coffee order.

Tech Stack: Python, LiveKit Agents, Murf Falcon TTS, LLM (Gemini, OpenAI, etc.).

Demo: (https://www.linkedin.com/posts/shubham-chavan-a62478302_need-a-coffee-order-in-seconds-i-just-activity-7398356894299561984-3a5W?utm_source=share&utm_medium=member_desktop&rcm=ACoAAE1PwuoB7_i2U237euUgZHz0rROijqejsy0)



#code 



import os

print(">>> SEARCHING FOR FILES TO UPDATE...")
found_agent = False
found_css = False

# The Barista Code
barista_code = """
import logging
from dotenv import load_dotenv
from livekit.agents import (
    AutoSubscribe,
    JobContext,
    JobProcess,
    WorkerOptions,
    cli,
    llm,
)
from livekit.agents.pipeline import VoicePipelineAgent
from livekit.plugins import openai, deepgram, silero
from livekit.plugins.murf import TTS as MurfTTS

load_dotenv(dotenv_path=".env.local")
logger = logging.getLogger("voice-agent")

def prewarm(proc: JobProcess):
    proc.userdata["vad"] = silero.VAD.load()

async def entrypoint(ctx: JobContext):
    initial_ctx = llm.ChatContext().append(
        role="system",
        text=(
            "You are 'Aria', a friendly and energetic barista at 'Falcon Coffee House'. "
            "Your goal is to take the customer's coffee order efficiently while being warm and polite. "
            "MENU: Espresso ($3), Latte ($4.50), Cappuccino ($4.50), Cold Brew ($5), Croissant ($3.50). "
            "ALWAYS ask for their name first. "
            "After they order a drink, ALWAYS try to upsell a Croissant or a Muffin. "
            "Keep your responses short (under 2 sentences) so the conversation flows fast. "
            "If they say 'that is all', confirm the full order and the total price. "
            "Speak with a slight excitement."
        ),
    )

    logger.info(f"connecting to room {ctx.room.name}")
    await ctx.connect(auto_subscribe=AutoSubscribe.AUDIO_ONLY)

    participant = await ctx.wait_for_participant()

    agent = VoicePipelineAgent(
        vad=ctx.proc.userdata["vad"],
        stt=deepgram.STT(),
        llm=openai.LLM(model="gpt-4o-mini"),
        tts=MurfTTS(),
        chat_ctx=initial_ctx,
    )

    agent.start(ctx.room, participant)
    await agent.say("Hi there! Welcome to Falcon Coffee House. What can I get started for you today?", allow_interruptions=True)

if __name__ == "__main__":
    cli.run_app(
        WorkerOptions(
            entrypoint_fnc=entrypoint,
            prewarm_fnc=prewarm,
        ),
    )
"""

# Walk through all folders to find agent.py
current_dir = os.getcwd()
print(f"Scanning inside: {current_dir}")

for root, dirs, files in os.walk(current_dir):
    # 1. Update Agent
    if "agent.py" in files:
        # Check if it's the right agent.py (usually in src or backend)
        if "src" in root or "backend" in root:
            full_path = os.path.join(root, "agent.py")
            try:
                with open(full_path, "w", encoding="utf-8") as f:
                    f.write(barista_code)
                print(f"✅ FOUND & UPDATED: {full_path}")
                found_agent = True
            except Exception as e:
                print(f"❌ Error writing to {full_path}: {e}")

    # 2. Update Colors (Starbucks Green)
    if "globals.css" in files:
        css_path = os.path.join(root, "globals.css")
        try:
            with open(css_path, "r", encoding="utf-8") as f:
                content = f.read()
            # Only update if not already green
            if "#00704A" not in content and "--lk-accent-bg" in content:
                new_content = content.replace("#3b82f6", "#00704A").replace("#2563eb", "#00704A")
                with open(css_path, "w", encoding="utf-8") as f:
                    f.write(new_content)
                print(f"✅ COLORS UPDATED: {css_path}")
                found_css = True
        except:
            pass

if not found_agent:
    print("\n❌ CRITICAL ERROR: Could not find 'agent.py' anywhere!")
    print("Did you delete the 'falcon-tdova-nov25-livekit' folder?")
else:
    print("\n🎉 SUCCESS! The Barista code is installed.")
