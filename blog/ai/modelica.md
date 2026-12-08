---
title: modelica 代码收集
date: 2025-12-12T21:10:55+08:00
tags: [ algo ]
---

- rust https://github.com/CogniPilot/rumoca

```shell
# ball 小球自由落体
# https://rumoca.cognipilot.org/tutorials/visualization/bouncing-ball-3d

model BouncingBall
  Real h(start = 1) "height";
  Real v(start = 0) "velocity";
  parameter Real g = 9.81 "gravity";
  parameter Real e = 0.7 "coefficient of restitution";
equation
  der(h) = v;
  der(v) = -g;
  when h < 0 then
    reinit(v, -e * pre(v));
  end when;
end BouncingBall;
```

```js
// ---- onInit: runs once when the 3D viewer mounts ----
ctx.onInit = (api) => {
  const { THREE, state } = api

  // Set a dark background for the scene
  state.scene.background = new THREE.Color(0x101010)

  // Add a directional light (sun-like) and soft ambient fill
  const light = new THREE.DirectionalLight(0xffffff, 1.0)
  light.position.set(2, 4, 3)
  state.scene.add(light)
  state.scene.add(new THREE.AmbientLight(0x404040, 0.9))

  // A grid helper gives visual ground-plane reference
  state.scene.add(new THREE.GridHelper(12, 24, 0x2f4f63, 0x2a2a2a))

  // Create a flat box to represent the floor
  const floor = new THREE.Mesh(
    new THREE.BoxGeometry(8, 0.1, 8),
    new THREE.MeshStandardMaterial({ color: 0x444444 })
  )
  floor.position.set(0, -0.05, 0)
  state.scene.add(floor)

  // Create the ball and store a reference in state so
  // onFrame can move it later
  state.ball = new THREE.Mesh(
    new THREE.SphereGeometry(0.15, 32, 24),
    new THREE.MeshStandardMaterial({ color: 0x3cb4ff })
  )
  state.scene.add(state.ball)
}

// ---- onFrame: runs every animation frame during playback ----
ctx.onFrame = (api) => {
  // Read the current height from the simulation results.
  // api.sampleIndex tracks the current timestep.
  const h = api.getValue('h', api.sampleIndex)

  // Update the ball's Y position to match the simulation
  if (api.state.ball) {
    api.state.ball.position.set(0, Number.isFinite(h) ? h : 0, 0)
  }
}
```

```shell
# Pendulum 双摆运动
# https://rumoca.cognipilot.org/tutorials/visualization/pendulum

model Pendulum
  Real theta(start = 0.5) "angle";
  Real omega(start = 0) "angular velocity";
  parameter Real L = 1.0 "length";
  parameter Real g = 9.81 "gravity";
  parameter Real b = 0.1 "damping";
equation
  der(theta) = omega;
  L * der(omega) = -g * sin(theta) - b * omega;
end Pendulum;
```
