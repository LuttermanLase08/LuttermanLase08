#!/usr/bin/env python3
# -*- coding: utf-8 -*-
# [ ENCRYPTED ] - [ ACCESS LEVEL: LUTTER ]

"""
╔══════════════════════════════════════════════════════════════════════╗
║  ░▒▓█ CYBERPUNK TERMINAL v2.0.4 - USER: LUTTER █▓▒░                             ║
╠══════════════════════════════════════════════════════════════════════╣
║  > WELCOME TO THE MATRIX                                                          ║
║  > SYSTEM: FULLY COMPROMISED                                                      ║
║  > REALITY: GLITCHING                                                             ║
╚══════════════════════════════════════════════════════════════════════╝
"""

import os
import sys
from time import sleep
from random import choice

class CyberPunk:
    """🧬 NEURAL INTERFACE v2.0"""
    
    def __init__(self):
        self.name = "LUTTER"
        self.rank = "NETRUNNER"
        self.age = 16
        self.sector = "CYBERSPACE"
        self.cred = 9999999
        
        # SKILL TREE
        self.cyberware = {
            "🐍 PYTHON": "[██████████] 100% - OVERCLOCKED",
            "🔓 SECURITY": "[████████░░] 85%  - BREACH PROTOCOL",
            "🌐 NETWORK": "[███████░░░] 70%  - PACKET SNIFFER",
            "⚡ SPEED": "[██████████] 100% - NEURAL ACCELERATOR",
            "☕ CAFFEINE": "[░░░░░░░░░░] 0%   - CRITICAL"
        }
        
    def boot_sequence(self):
        boot = """
        ════════════════════════════════════════════════════
        ⚡ INITIALIZING NEURAL LINK...
        ⚡ LOADING PYTHON MODULES...
        ⚡ BYPASSING FIREWALL...
        ⚡ ACCESS GRANTED TO THE GRID
        ⚡ WELCOME BACK, LUTTER
        ════════════════════════════════════════════════════
        """
        return boot
    
    def matrix_code(self):
        """💊 THE MATRIX GLITCH"""
        chars = "01アイウエオカキクケコサシスセソタチツテトナニヌネノ"
        line = ''.join(choice(chars) for _ in range(50))
        return f"\033[32m{line}\033[0m"
    
    def current_mission(self):
        return """
        ⚡ PRIMARY:  HACK THE PLANET
        ⚡ SECOND:   FIND ZERO-DAYS
        ⚡ URGENT:   REFILL COFFEE RESERVES
        """

# [ BOOTING SEQUENCE ]
print("\033[32m")  # Green text like Matrix
lutter = CyberPunk()
print(lutter.boot_sequence())

print(f"""
┌─────────────────────────────────────────────────────┐
│  ░█▀█░█▀█░█▀▄░▀█▀░█▀█░█▀▀░█▀▀  ░█▀█░█▀█░█░█░█▀▄░█▀▀  │
│  ░█▀█░█░█░█▀▄░░█░░█░█░█░█░▀▀█  ░█▀▀░█▀█░█░█░█░█░█▀▀  │
│  ░▀░▀░▀▀▀░▀░▀░░▀░░▀▀▀░▀▀▀░▀▀▀  ░▀░░░▀░▀░▀▀▀░▀▀░░▀▀▀  │
└─────────────────────────────────────────────────────┘
""")

print("[ SYSTEM DIAGNOSTICS ]")
for skill, level in lutter.cyberware.items():
    print(f"  {skill}: {level}")

print("\n[ CURRENT DIRECTIVES ]")
print(lutter.current_mission())

# [ MATRIX RAIN EFFECT ]
print("\n[ NEURAL ACTIVITY DETECTED ]")
for _ in range(5):
    print(lutter.matrix_code())

print("""
╔═══════════════════════════════════════════════════════╗
║  💀 "They told me I couldn't hack the mainframe.                ║
║     They were right. I hacked reality instead."                 ║
║                                   - LUTTER, 2008                ║
╚═══════════════════════════════════════════════════════╝
""")

print("[ TRANSMISSION ENDED ]")
print("[ > ] ENTERING STEALTH MODE...")
