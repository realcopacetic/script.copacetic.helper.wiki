## Current
1. BaseBuilder.process_elements()  
   ├── Iterates over self.loop_values (dict or list) → {"movies": ["list", "grid"], "tvshows": ["strip"]}  
   ├── Calls _resolve_element() for each loop item  
   │   ├── Iterates over element_data["items"] → ["list", "showcase", "strip", "grid"]  
   │   │   ├── Iterates over ensure_list(loop_values) → ["list", "grid"] (for "movies")  
   │   │   │   ├── Builds placeholders → {"{content_type}": "movies", "{item}": "list"}  
   │   │   │   ├── Resolves data → {"views_list_movies_visible": "Skin.String(movies_view, list)"}  
   │   │   │   ├── Evaluates conditions → Returns "Container.Content(movies)"  
   │   │   │   ├── Stores results in processed_results → {"views_list_movies_visible": {"Container.Content(movies)"}}  
   │   │   │   ├── Stores placeholders in placeholder_map → {"movies": {"{item}": "list"}}  
   │   │   ├── Constructs final_results dictionary → {"views_list_movies_visible": "Container.Content(movies)"}  
   │   ├── Yields final_results and placeholder_map  

2. expressionsBuilder._resolve_element()  
   ├── Calls BaseBuilder._resolve_element() to get initial processed_results → {"views_list_movies_visible": "Container.Content(movies)"}  
   ├── Iterates over processed_results again to apply fallback logic  
   │   ├── Checks missing items → If "grid" missing, applies fallback "list"  
   │   ├── Updates final_results → {"views_grid_movies_visible": "invert()"}  
   │   ├── Yields final_results  

3. skinsettingsBuilder._resolve_element()  
   ├── Iterates over element_data["items"] → ["fanart", "poster", "square"]  
   │   ├── Iterates over loop_values → ["movies", "tvshows"]  
   │   │   ├── Builds placeholders → {"{content_type}": "movies", "{item}": "fanart"}  
   │   │   ├── Resolves data → {"movies_layout_fanart": "Skin.String(movies_layout, fanart)"}  
   │   │   ├── Evaluates conditions → Returns "true"  
   │   │   ├── Stores results in processed_results → {"movies_layout_fanart": "true"}  
   │   ├── Constructs final_results dictionary → {"movies_layout_fanart": "true"}  
   ├── Yields final_results  

## Proposed
1. BaseBuilder.process_elements()  
   ├── Iterates over self.loop_values (dict or list) → {"movies": ["list", "grid"], "tvshows": ["strip"]}  
   ├── Calls _resolve_element() for each loop item  

2. BaseBuilder._resolve_element()  
   ├── Uses itertools.product() to flatten element_data["items"] and loop_values iteration  
   │   ├── Input: ("list", "grid") × ["list", "showcase", "strip", "grid"]  
   │   ├── Output: [("list", "list"), ("list", "showcase"), ("grid", "list"), ...]  
   ├── Uses itertools.starmap() to process placeholders in bulk  
   │   ├── Input: [("movies", "list"), ("movies", "grid")]  
   │   ├── Output: [{"{content_type}": "movies", "{item}": "list"}, {"{content_type}": "movies", "{item}": "grid"}]  
   ├── Uses a single batch resolver call to resolve all elements at once  
   │   ├── Input: [{"views_list_movies_visible": "Skin.String(movies_view, list)"}]  
   │   ├── Output: {"views_list_movies_visible": "Container.Content(movies)"}  
   ├── Uses a single batch evaluator call to process conditions at once  
   ├── Constructs final_results dictionary in one step  
   │   ├── {"views_list_movies_visible": "Container.Content(movies)", "views_grid_movies_visible": "invert()"}  
   ├── Yields final_results  

3. expressionsBuilder._resolve_element()  
   ├── Calls BaseBuilder._resolve_element() to get initial processed_results  
   ├── Uses itertools to batch process fallback logic in one pass  
   │   ├── Input: {"views_list_movies_visible": "Container.Content(movies)"}  
   │   ├── Output: {"views_grid_movies_visible": "invert()"}  
   ├── Yields optimized final_results  

4. skinsettingsBuilder._resolve_element()  
   ├── Uses itertools.product() to flatten iterations  
   │   ├── Input: ["movies", "tvshows"] × ["fanart", "poster", "square"]  
   │   ├── Output: [("movies", "fanart"), ("movies", "poster"), ("movies", "square"), ...]  
   ├── Uses batch resolver and evaluator processing  
   ├── Constructs final_results dictionary efficiently  
   ├── Yields optimized final_results  

