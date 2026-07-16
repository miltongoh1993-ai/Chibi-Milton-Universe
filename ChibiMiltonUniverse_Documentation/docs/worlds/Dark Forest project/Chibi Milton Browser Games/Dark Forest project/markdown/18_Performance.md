# 18. Performance and Optimization

Targets:

- Desktop: 60 FPS
- Mid-range mobile: 30-60 FPS

Rules:

- Use faceless trees for 80-90% of the forest
- Limit faced emissive trees to 10-20%
- Activate enemy AI only near the player or in the current zone
- Use instancing and shared materials for trees
- Use compressed GLBs and web-appropriate textures
- Use local rain rather than map-wide simulation
- Pool projectiles, smoke, and repeated VFX where practical
- Optimize both skyboxes before implementation
- Avoid unnecessary transparent materials and excessive draw calls
- Test on iPhone Safari, iPad Safari, Android Chrome, and desktop browsers
