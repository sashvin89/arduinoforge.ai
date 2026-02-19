#!/usr/bin/env python3
"""
ArduinoForge – HTML Generator Script Reference
================================================
Documents the configuration schema and project data structure used by the
CREAO agentapp (miniapp_id: fDXrAQ9Wu1) to generate the ArduinoForge website.

GOLDEN PATH NOTE:
  In the prior session, generate_html.py was missing from the amazing-landing-page
  skill directory. The agent must ALWAYS use the Write tool directly to produce
  the HTML — never call an external Python script. This file is a REFERENCE ONLY
  for documenting structure and defaults.

Usage: Reference only. Future agents use the Write tool to produce HTML inline.
"""

# ---- Default configuration (mirrors Form fields) ----
DEFAULTS = {
    "site_name":               "ArduinoForge",
    "tagline":                 "Step-by-step guides, circuit diagrams, and ready-to-upload Arduino code.",
    "neon_color":              "#00c8ff",   # neon blue
    "neon_color2":             "#00ff9d",   # neon green
    "bg_color":                "#050b18",   # deep navy
    "projects_to_include":     "all",       # comma-sep project titles, or "all"
    "include_ai_chat":         True,
    "include_dark_mode":       True,
    "include_particle_bg":     True,
    "include_filter_bar":      True,
    "include_project_modals":  True,
}

# ---- Master project list (used to populate PROJECTS JS array) ----
MASTER_PROJECTS = [
    {
        "id": 1, "emoji": "🤖",
        "title": "Obstacle Avoiding Robot",
        "desc": "An autonomous robot that detects and avoids obstacles using an ultrasonic sensor and servo motor.",
        "difficulty": "intermediate", "tags": ["robotics", "motor"],
        "stars": 4.8, "reviews": 342,
        "components": ["Arduino Uno","HC-SR04 Ultrasonic Sensor","L298N Motor Driver",
                        "2× DC Motors","SG90 Servo Motor","9V Battery Pack",
                        "Jumper Wires","Chassis Kit"],
        "circuit_pins": "HC-SR04 Trig→9, Echo→10. L298N ENA→3, IN1→4, IN2→5, IN3→6, IN4→7, ENB→8. Servo→11.",
        "key_functions": ["measureDistance()", "moveForward()", "turnRight()", "stopMotors()"],
        "steps": 7,
    },
    {
        "id": 2, "emoji": "〰",
        "title": "Line Following Robot",
        "desc": "A robot that follows a black line on a white surface using IR sensors.",
        "difficulty": "beginner", "tags": ["robotics", "motor"],
        "stars": 4.9, "reviews": 518,
        "components": ["Arduino Uno","2× IR Sensor Modules","L298N Motor Driver",
                        "2× DC Motors","7.4V LiPo Battery","Jumper Wires","Robot Chassis"],
        "circuit_pins": "Left IR OUT→2, Right IR OUT→3. L298N ENA→9, IN1→4, IN2→5, IN3→6, IN4→7, ENB→10.",
        "key_functions": ["loop() with digitalRead logic"],
        "steps": 7,
    },
    {
        "id": 3, "emoji": "🦾",
        "title": "Robotic Arm",
        "desc": "A 4-DOF servo-powered robotic arm controllable via serial commands.",
        "difficulty": "advanced", "tags": ["robotics"],
        "stars": 4.7, "reviews": 201,
        "components": ["Arduino Uno","4× SG90 Servo Motors","Joystick Module (optional)",
                        "5V 3A Power Supply","Jumper Wires","3D Printed Arm Frame"],
        "circuit_pins": "Servo 1 (base)→3, Servo 2 (shoulder)→5, Servo 3 (elbow)→6, Servo 4 (gripper)→9.",
        "key_functions": ["Serial command parser: B/S/E/G + angle"],
        "steps": 7,
    },
    {
        "id": 4, "emoji": "🚗",
        "title": "Smart Car",
        "desc": "A Bluetooth-controlled smart car with speed control via smartphone app.",
        "difficulty": "intermediate", "tags": ["robotics", "motor"],
        "stars": 4.6, "reviews": 389,
        "components": ["Arduino Uno","HC-05 Bluetooth Module","L298N Motor Driver",
                        "4× DC Motors","9V Battery","Jumper Wires","Smart Car Chassis"],
        "circuit_pins": "HC-05 TX→RX(0), RX→TX(1) via divider. L298N ENA→5, IN1→4, IN2→3, IN3→8, IN4→7, ENB→6.",
        "key_functions": ["go(a,b,c,d)", "Serial.read() → F/B/L/R/S commands"],
        "steps": 7,
    },
    {
        "id": 5, "emoji": "🚪",
        "title": "Automatic Door System",
        "desc": "A PIR-triggered automatic door opener with servo motor and LED indicators.",
        "difficulty": "beginner", "tags": ["automation"],
        "stars": 4.5, "reviews": 156,
        "components": ["Arduino Uno","PIR Motion Sensor","SG90 Servo Motor",
                        "Red LED","Green LED","2× 220Ω Resistors","Jumper Wires"],
        "circuit_pins": "PIR OUT→7, Servo→9, Green LED→4, Red LED→5.",
        "key_functions": ["millis()-based 3s auto-close timer"],
        "steps": 7,
    },
    {
        "id": 6, "emoji": "⚙",
        "title": "Conveyor Belt Model",
        "desc": "A mini conveyor belt with variable speed control and IR-based object counter.",
        "difficulty": "intermediate", "tags": ["automation", "motor"],
        "stars": 4.4, "reviews": 98,
        "components": ["Arduino Uno","DC Motor","L298N Motor Driver","IR Sensor",
                        "Potentiometer","LCD 16×2","I2C Module","Jumper Wires"],
        "circuit_pins": "L298N ENA→3(PWM), IN1→4, IN2→5. IR→7. Pot→A0. LCD I2C SDA→A4, SCL→A5.",
        "key_functions": ["map(analogRead, 0,1023, 0,255) for speed", "object counter with edge detect"],
        "steps": 7,
    },
    {
        "id": 7, "emoji": "✏",
        "title": "CNC Mini Plotter",
        "desc": "A 2-axis mini CNC plotter that draws patterns using GRBL + stepper motors.",
        "difficulty": "advanced", "tags": ["automation", "motor"],
        "stars": 4.9, "reviews": 174,
        "components": ["Arduino Uno","GRBL Shield","2× NEMA 17 Stepper Motors",
                        "A4988 Stepper Drivers","SG90 Servo (pen lift)",
                        "12V 2A Power Supply","Linear Rails","Jumper Wires"],
        "circuit_pins": "Flash GRBL firmware. X stepper→X terminals, Y stepper→Y terminals. Servo→Z servo output. 12V to shield.",
        "key_functions": ["GRBL G-code streaming", "G21/G90/M3/M5 commands", "UGS sender"],
        "steps": 7,
    },
]

# ---- HTML structural sections (order of generation) ----
HTML_SECTIONS = [
    "css_variables",        # :root with neon/bg colors from form inputs
    "google_fonts",         # Poppins CDN link
    "nav",                  # sticky glassmorphism + logo + links + search + theme toggle
    "mobile_menu",          # hamburger dropdown
    "hero_canvas",          # animated particle network (conditional)
    "hero_content",         # badge + h1 + tagline + CTA buttons + stats row
    "projects_section",     # filter bar (conditional) + project grid
    "how_it_works",         # 3-step cards
    "why_section",          # 4 feature cards
    "ai_chat_section",      # AI helper (conditional)
    "cta_section",          # centered CTA box
    "footer",               # 4-col + social links
    "modal",                # project detail modal overlay (conditional)
    "toast",                # notification toast
    "js_project_data",      # PROJECTS array
    "js_render",            # renderProjects(), openProject(), filter/search
    "js_modal",             # modal open/close, copy code, stars, mark done
    "js_theme",             # theme toggle
    "js_nav",               # hamburger, smooth scroll
    "js_canvas",            # hero canvas particle animation (conditional)
    "js_observers",         # IntersectionObserver for .anim and stat counters
    "js_ai_chat",           # AI chat keyword responses (conditional)
    "js_toast",             # showToast utility
]

# ---- Color scheme presets for quick reference ----
COLOR_PRESETS = {
    "neon_blue_green":  {"neon": "#00c8ff", "neon2": "#00ff9d", "bg": "#050b18"},
    "neon_purple_pink": {"neon": "#a855f7", "neon2": "#ec4899", "bg": "#0a0518"},
    "neon_red_orange":  {"neon": "#ff4444", "neon2": "#ff9d00", "bg": "#180505"},
    "neon_yellow_cyan": {"neon": "#fbbf24", "neon2": "#22d3ee", "bg": "#0a0b08"},
}

if __name__ == "__main__":
    print("ArduinoForge Generator — Reference Script")
    print(f"Default site name: {DEFAULTS['site_name']}")
    print(f"Projects available: {len(MASTER_PROJECTS)}")
    print(f"HTML sections: {len(HTML_SECTIONS)}")
    print("NOTE: Agent uses Write tool directly — this script is structural reference only.")
