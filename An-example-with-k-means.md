Let's look at a first example of using the `Clustering` library. We will need some data to cluster: the following [page](https://cs.joensuu.fi/sipu/datasets/) contains many interesting ones. Let us open some useful modules: `Vplot` corresponds to the `vplot` 2d plotting library while `Batteries` is an extended standard library. `Clustering` is the entrypoint of the clustering library, which contains the functors we are interested in.

```OCaml
open Batteries
open Vplot
open Clustering
```
The `K_means` functor expects to be given a module containing the type of data to be clustered, a distance function and a function to compute averages of arrays of elements. We're going to cluster 2d points. It so happens
that `Vplot` has already such a type built-in in module `Pt` (it is in fact at thin interface over `gg`'s `V2` module), so let's use it!

```OCaml
module Elt =
struct 

  type t = Pt.t

  let dist pt1 pt2 =
    Pt.(norm (pt2 - pt1))

  let mean arr =
    let sum =
      Array.fold_left Pt.(+) Pt.zero arr
    in
    let ilen = 1.0 /. float (Array.length arr) in
    Pt.scale sum ilen

end
```

We can now instantiate the `K_means` module.

```OCaml
module M = K_means.Make(Elt)
```
Simple. Let's load some data! That's not really related to K-means, so I'll assume that you successfully created an array of `Pt.t` elements. We'll use the following dataset: [https://cs.joensuu.fi/sipu/datasets/D31.txt](https://cs.joensuu.fi/sipu/datasets/D31.txt).

```OCaml
let load_file filename = ...

let points = 
  load_file "D31.txt"
```
Perfomrming the clustering is then a simple matter. For this first example, let us say we fix `k=20`, that we use the initialisation method "k-means++" and that we fix the number of iterations to be equal to 25.

```OCaml
let clusters = M.k_means ~k:20 ~init:`KmeansPP ~elements:points ~termination:(`Num_iter 25)
```
The variable `clusters` is of type `M.t array array`, which is equal to `Pt.t array array`. If everything went according to plan, then the length of `clusters` should be equal to k. But it can happen that some classes become empty - so beware! Let's plot the result.

```OCaml
let _ =
  (* Massage data into something we can feed to the Scatter plot module *)
  let clusters = Array.map (fun points ->
      let open Scatter in
      { data = points; plot_type = Enum.get_exn enum_scatter }
    ) clusters 
  in
  (* Set size of window *)
  let viewport = Viewport.AutoY { xsize = Units.mm 150.0 } in
  let cmds = Scatter.plot ~options:[] ~viewport ~data:(Array.to_list clusters) in
  Plot.plot_pdf "first_example.pdf" (Plot.Cmd [cmds])
```
Here is the result.

![](https://github.com/igarnier/clustering/blob/master/wiki/first_example.png)

This looks like something. However, we're not done yet. Clearly, k is too small to account for all the clusters present in the data. How to cope with that? Well, let's try several ks. In order to assess the quality of the clustering as a function of k, we're going to plot k against the `cost` of each resulting configuration.

```OCaml
let ks = List.range 2 `To 80 in  

let clusterings = 
  List.map (fun k ->
      M.k_means ~k ~init:`KmeansPP ~elements:points ~termination:(`Num_iter 25) 
    ) ks

let costs = List.map (fun classes -> M.cost ~classes) clusterings
```

Let's plot k against the cost.

```OCaml
let _
  Easy.plot
    ~name:"accuracy.pdf" 
    ~options:[ `Xaxis [`Label "k"];
               `Yaxis [`Label "cost"];
               `Caption "OCaml k-means accuracy";
               `Caption_pos `Below
             ]
    (ks |> Array.of_list |> Array.map float |> Owl.Vec.of_array)
    [(cost |> Array.of_list |> Owl.Vec.of_array)]
```
Here's the result.

![](https://github.com/igarnier/clustering/blob/master/wiki/accuracy.png)

We notice that past roughly 30/40 classes, there is not net gain in increasing the number of classes. So the right k must be in this interval (as you have probably guessed from the filename, the perfect k is 35).

There is still something strange going on, though: the total cost should intuitively be monotonically decreasing as k increases. Of course that's not necessary true since the initialisation is random and the algorithms only perform a local search. We can alleviate this by using the multi-start routines, which select `nstart` random initialisation points for the algorithm and select the best result.

```OCaml
let costs_clusterings =
  List.map (fun k ->
      MultiStart.multi_start ~nstarts:30 ~f:(fun () ->
          let classes = M.k_means ~k ~init:`KmeansPP ~elements:points ~termination:(`Num_iter 25) in
          M.cost classes, classes
        )
    ) ks

let mstart_costs, clusterings = List.split costs_clusterings

let _ =
  Easy.plot
    ~name:"accuracy_multistart.pdf" 
    ~options:[`Xaxis [`Label "k"];
              `Yaxis [`Label "cost"];
              `Caption "k-means cost vs k";
              `Caption_pos `Below;
             ]
    (ks |> Array.of_list |> Array.map float |> Owl.Vec.of_array)
    [(costs |> Array.of_list |> Owl.Vec.of_array);
     (mstart_costs |> Array.of_list |> Owl.Vec.of_array)
    ]
```
Here, we selected nstarts=30, which is certainly overkill but which gives us an idea of how far from the true minimiser we are when not using multi-start. Plotting the result, we see that the multi-start curve (in green) is indeed a much more regular lower enveloppe to the previous one.

![](https://github.com/igarnier/clustering/blob/master/wiki/accuracy_multistart.png)

To conclude this example, the `K_medoids` module works exactly in the same way, except that one doesn't need to provide a `mean` function. `k-medoids` is more costly but it is admitted that it produces better clusterings that `k-means`.
 