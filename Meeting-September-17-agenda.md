```
------------------------------------------------------------------------------
What did we do:

cameras
  design-time nav, right click in 2d 3d
  viewport menu commands
  default 2d and 3d viewport

fog

terrains

github / gitlab / jenkins
  show github / gitlab

material_properties just for autogen
  (for materials, we want to have a different approach - components to customize it,
  no special rule to replace,
  just assign manually)
mipmaps possible
focus on
  AMD Compressonator, also in Docker
  ktx

drag drop

not-quake

Patreon changes

------------------------------------------------------------------------------
Plans:
- immediate:
  - physics, joints
    - physics joints:
      - (connect 2 rigid bodies, so that whole connections acts naturally when something collides with one rigid body)
      - configure them in editor too
      - you can configure them in editor
      - customize anchor position
      - see afected transforms as wireframe
      - limits for joint rotation
      - rope to hang something
      - can be used to create a chain
      - breakcable configurable

    - BTW change whole rendering to wireframe
  - memory optim

still valid: https://castle-engine.io/wp/2022/01/01/summary-of-2021-plans-for-2022/

done:
- cameras
- almost: physics
- lights
- documentation, website improvements
- 7.0-alpha2 (in January 2022 :)
definitely:
- ai behavios, new fps_game
- nodes optim
- Steam
- 7.0 !!!
maybe:
- TCastleEnvironmentLight
- materials customization
- WebGL

https://gic.gd/ - october 7-9

maybe salamanca next year :)

next weekend: beginning of december
------------------------------------------------------------------------------
TODO:

simple example of animating by code on a "stick humanoid" - post on Discord in evening

skąd ten "Access violation" w edytorze

post summary of meeting

------------------------------------------------------------------------------
TODO future:

(Potential feature idea: making this "pivot for Examine" explicitly configurable would be nice.)

Would it be possible to implement drag and drop from the file manager under windows for assets or from Natilus under linux? Also it would be rather nice if it created a symbolic link rather copied a file to a project rather than do a real copy. An option to perform a hardcopy or pull in and replace all the links with real files would also be great.

    Yes, this is good idea, thank you!

    Definitely an import on drag+drop would be useful.

    Extending this with symlinks is an interesting idea. (And with symlinks on Windows, could be cross-platform.) I'm not sure -- on one hand this is very powerful, on the other hand this is non-standard, we'd have to make sure to communicate it clearly to users. Hm, but I would like to play with it. I agree it would be very nice extra feature.

can physics be used for prediction?
```