# 🚀 Getting Started

## **🎮 How to Use**
There are two ways to set up RingSelectorUI:  
1. Using the Prefab  
2. Manual Setup  

## **Quick Setup: Use the Prefab**
If you want a quick setup, you can use the pre-built prefab:

1. Open Unity and navigate to the Project Window.
2. Go to RingSelector/Prefabs/UI/.
3. Drag Ring Selector UI.prefab into the Canvas.
4. Done! 🎉 The prefab includes:
   - A fully configured RingSelectorUI.
   - Properly set buttons, animations, and layout.
   - Ready-to-use RingElement placeholders.

## **Manual Setup**
If you prefer to set it up manually, follow these steps:

### 1️⃣ Add RingSelectorUI to a UI Panel
- Open Unity and navigate to the Hierarchy window.
- Right-click → UI → Panel (Make sure it’s inside a Canvas).
- Attach the RingSelectorUI component to the Panel.

### 2️⃣ Assign RingElement Objects
- Create multiple RingElement objects.
- Drag and drop them into the RingSelectorUI Inspector List (_ringElementList).

### 3️⃣ Customize in the Inspector
| Setting     | Description                          |
|--------------|--------------------------------------|
| **Ring Radius X** | Controls the horizontal spread of elements      |
| **Ring Radius Y** | Controls the vertical spread (depth effect)    |
| **Rotation Speed** | Adjusts the smoothness of animations |
| **Min Scale Factor** | Defines how small elements appear in the background            |

## **📌 Notes**
- Ensure DoTween is installed before running animations.  
- If UI buttons don't work, check Canvas settings.  
- To debug click issues, enable Debug.Log() in OnRotationCompleted().  

---
[🏠 Home](https://github.com/dennis112999/Unity-Ring-Selector-UI/wiki/%F0%9F%8F%A0Home) | 
[📦 Installation](https://github.com/dennis112999/Unity-Ring-Selector-UI/wiki/%F0%9F%93%A6-Installation)