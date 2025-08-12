## Basics Part

### **1️⃣ Importing Three.js**

```js
import * as THREE from 'three';
```

- This pulls in the entire three.js library.
- The `THREE` namespace holds all the classes you’ll need (Scene, Camera, Mesh, Material, etc.).

---

### **2️⃣ Creating the Scene**

```js
const scene = new THREE.Scene();
```

- Think of a scene like a **container** that holds all objects, lights, and cameras.
- Nothing will show up unless it’s in a scene.

---

### **3️⃣ Creating a Mesh (Geometry + Material)**

```js
const geometry = new THREE.BoxGeometry(1, 1, 1); // shape
const material = new THREE.MeshBasicMaterial({ color: 'purple' }); // look
const mesh = new THREE.Mesh(geometry, material); // combine shape + look
scene.add(mesh); // put it into the scene
```

- **Geometry**: Defines the shape (in this case, a cube 1×1×1).
- **Material**: Defines how it looks (color, texture, shininess).
- **Mesh**: A combination of geometry + material that can be rendered.
- `scene.add(mesh)`: Without this, the cube doesn’t exist in the scene.

---

### **4️⃣ Setting up the Camera**

```js
const aspect = {
  width: window.innerWidth,
  height: window.innerHeight,
};
const camera = new THREE.PerspectiveCamera(75, aspect.width / aspect.height, 1, 2000);
camera.position.z = 3;
camera.position.x = 1;
camera.position.y = 1;
scene.add(camera);
```

- **PerspectiveCamera** mimics human vision:

  - **75**: Field of view (FOV) in degrees.
  - **aspect.width / aspect.height**: Prevents stretching.
  - **1**: Near clipping plane (how close things can be before disappearing).
  - **2000**: Far clipping plane (how far things can be before disappearing).

- `camera.position`: Moves the camera so we’re not stuck inside the cube.

---

### **5️⃣ Setting up the Renderer**

```js
const canvas = document.querySelector('.draw'); // find <canvas class="draw">
const renderer = new THREE.WebGLRenderer({ canvas }); // uses WebGL
renderer.setSize(aspect.width, aspect.height); // match screen size
renderer.render(scene, camera); // draw the scene from camera’s POV
```

- The renderer actually **draws** everything into a `<canvas>`.
- **WebGLRenderer**: Uses your GPU to render 3D graphics.
- `.render(scene, camera)`: Looks through the camera and paints the scene.

---

### **📌 How It All Connects**

1. **Scene** holds your 3D objects.
2. **Camera** defines the viewer’s point of view.
3. **Renderer** draws what the camera sees in the scene onto the canvas.
4. Without one of these 3 parts, nothing will appear.

---

## Animation Part

This code creates a smooth **animation loop** that ensures your 3D objects are rendered and updated consistently across different devices. Let’s break it down:

---

### **1️⃣ Clock Setup**

```js
const clock = new THREE.Clock();
```

- **`THREE.Clock`**: It’s used to keep track of the time that has passed since the clock was created.
- It's essential for **frame-independent animation** because it helps account for the difference in frame rates across devices.

---

### **2️⃣ The Animation Function**

```js
const animate = () => {
```

- **`animate`** is the function responsible for updating your animation.
- This function will be **called repeatedly** to create the animation loop.

---

### **3️⃣ Elapsed Time Calculation**

```js
const elapsedTime = clock.getElapsedTime();
```

- **`getElapsedTime()`**: This method returns the total time (in seconds) since the clock was started.
- The **elapsed time** is useful to ensure that the animation’s behavior doesn’t depend on the frame rate (how fast the device is rendering frames).
- **Why this is important**: If you just use a constant value like `0.01`, the animation speed will differ on devices with different frame rates (60 FPS vs 120 FPS). Using **elapsed time** makes sure the speed of the animation remains consistent across all devices.

---

### **4️⃣ Update Rotation**

```js
meshT.rotation.y = elapsedTime * Math.PI * 2;
```

- This **updates the rotation** of a 3D object (`meshT`), specifically rotating it along the **Y-axis**.
- **`elapsedTime * Math.PI * 2`**: This creates a **smooth rotation** over time:

  - **`Math.PI * 2`**: This represents a full **360-degree rotation** (since `Math.PI` is 180 degrees).
  - The rotation is scaled by **`elapsedTime`**, so the object will rotate constantly, but the speed will be **independent of frame rate**.

---

### **5️⃣ Rendering the Scene**

```js
renderer.render(scene, camera);
```

- **`renderer.render(scene, camera)`**: This draws the scene as viewed through the camera onto the canvas.
- It’s responsible for rendering the updated scene every time `animate()` is called.

---

### **6️⃣ Request Animation Frame**

```js
window.requestAnimationFrame(animate);
```

- **`requestAnimationFrame(animate)`** is a browser method that tells the browser to run the `animate` function **before the next repaint**. This ensures that the animation runs at an appropriate **frame rate** (usually 60 frames per second or whatever the display refresh rate is).
- **Why use this**: It makes the animation smoother and more efficient, as it only renders when the browser is ready for the next frame.

---

### **7️⃣ Starting the Animation**

```js
animate();
```

- **Calling `animate()`** starts the animation loop. The first call triggers the function and the `requestAnimationFrame` ensures that the function will be called repeatedly.

---

### **Summary of What’s Happening**

- **`THREE.Clock`** tracks time since the start of the animation.
- **`elapsedTime`** is used to update the **rotation** of the mesh, making the rotation frame rate-independent.
- **`requestAnimationFrame`** ensures the animation runs smoothly and efficiently, keeping it in sync with the display’s refresh rate.
- The loop calls itself **60 times per second** (or more, depending on your device's frame rate), and the scene is continuously updated and rendered.

This is the foundation of smooth, frame-independent animations in **three.js**.

Would you like to dive deeper into any specific part, such as working with different types of animations or exploring more about `THREE.Clock`?
