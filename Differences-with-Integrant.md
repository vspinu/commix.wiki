- __In Integrant system maps and component maps are different things__ 

  System map is a flat single level map with prototype keys as entries:

  ```clojure
  ;; integrant config
  {:ns/key   {:a 1}
   :ns2/key2 {:b (ig/ref :ns/key)}}
  ```

  In Commix system and component configurations follow same rules. System config
  maps can be freely reused within other systems.

- __Integrant confounds prototype keys with names of instantiated components__

  The entry `:ns/key` above specifies both the prototype key (providing the
  behavior) and the name of the "instantiated" component (providing a way to
  name and reference components within the system map). 
  
  When you have several components inheriting from same prototype keys you need
  to recur to composite keys.
    
  ```clojure
  ;; integrant config
  {[:ns/key :com1] {:a 1}
   [:ns/key :com2] {:b (ig/ref :com1)}}
  ```
  
- __No provision for grouped components__

   The following is not possible in integrant:
  
  ```clojure
  {:coms {:A (cx/com :ns/key)
          :B (cx/com :ns/key)}
   :com1 (cx/com :ns2/key2
           {:coms (cx/ref :coms)})}
  ```
- __No provision for nested components.__ 

  Integrant enforces flat systems. Even with small systems this often leads to
  confusing layout and makes visual inspection and reasoning about dependencies
  hard.
  
  Often a component `:A` depends on another component `:B` but no other component
  depends on `:B`. In integrant you have to write
  
  ```clojure
  {:ns-a/A {,,,}
   :ns-b/B {:a (ig/ref :ns-a/A)}}
   ```

  In Commix you can write it directly as a nested component:
  
  ```clojure
  {:B (cx/com :ns-b/B
        {:a (cx/com :ns-a/A)})}
  ```

  Besides being more parsimonious Commix architecture emphasizes dependency
  relationship and makes it clear that component `[:B :a]` cannot be accessed by
  other components in the system map except of `:B`.

- __No provision for modules or plugable configurations__

  Currently there is no way in Integrant to plug in an external
  configuration. In Commix it is as natural as adding a component to the map.
  
  ```clojure
  (def sys {:par 0
            :A (cx/com :ns/key {:a (cx/ref :par)})
            :B (cx/com :ns2/key2)})
  
  (def system
    {:sub-sys1 (cx/com sys {:par 1})
     :sub-sys2 (cx/com sys {:par 2})})
  ```

- __Artificial distinction between return and no-return methods__ 

  In integrant some methods are named with `!` (`halt-key!`,
  `suspend-key!`). Bang `!` is there to emphasize that the return value of a
  method is not used to update the system map. Arguably this is a somewhat
  confusing and non-idiomatic semantics.
  
  In Commix values returned from all methods are automatically assoced into system
  map allowing for idiomatic clojure pipelines which don't enforce
  side-efectfull components.
  
- __Provision for side-efectufull systems only__ 

  Integrant was designed for side efectfull components only.  All Integrant's
  methods are suposed to operate on original system map (which is first built
  from the config). For instance return values of `halt!` or `suspend!` never
  end up into the system map.
  
  In Commix each action returns a modified system map which can be passed to the
  following action in the pipeline:
  
  ```clojure
  (-> config
      (init)
      (suspend [[:some :path] [:other :path]])
      (resume)
      (halt))
  ```

- __No uniform life-cycle system__

  Integrant's life-cycle system doesn't follow a coherent pattern. For instance
  `init` takes a config and returns a system by running a build process which at
  some stage involves running `init-key` on components.  `suspend!` and `halt!`
  take in systems and their return values are suposed to be discarded. `resume!`
  takes in two system maps!
  
  In Commix config is part of the life-cycle - "config" == "uninitialized
  system" and `init` is no more special than any other life-cycle action.  Every
  life-cycle method takes in a system and returns a system. Every life-cycle
  action maps directly to life-cycle key method and writing custom life-cycle
  methods is close to trivial.
  
- __No supervision of the life-cycle order__

  In Integrant (as well as other frameworks) it's up to the user to ensure that
  methods are either fully idempotent or what they run in correct order. For
  instance, it's up to you to run `(halt! sys [:key1 :key2])` and then ensure
  that next `init` runs on keys `[:key1 :key2]` and their dependencies but no
  other keys.
  
  In Commix there is an enforced order of actions. For instance, you can run init
  on uninitialized or halted component but not on suspended one.


- __IDE Completion of parameters is hard or impossible__

  Because Integrant's config are plain maps, it would be hard to design
  completion systems for IDEs. In Commix, as components are declared with
  cx/com markers, it is straightforward to add support for completion which would pick
  argument names from `init-key` method.
