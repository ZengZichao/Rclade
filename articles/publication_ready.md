# Publication-Ready Output

## Color-Blind Friendly Palettes

Rclade defaults to the `viridis` palette, which is: - Color-blind
friendly - Grayscale friendly - Perceptually uniform

``` r

library(Rclade)
data(example_tree)

# Default viridis palette
p <- plot_timetree(example_tree, rank = "phylum",
                   taxonomy_format = "GTDB",
                   add_timescale = FALSE)
#> 
#> ============================================================
#>            Rclade: Phylogenetic Tree Visualization
#> ============================================================
#> 2026-12-21T06:15:55.979+00:00 | INFO     | Starting plot_timetree pipeline
#> 2026-12-21T06:15:55.980+00:00 | INFO     | Tree input               : phylo object
#> 2026-12-21T06:15:55.980+00:00 | INFO     | Rank                     : phylum
#> 2026-12-21T06:15:55.980+00:00 | INFO     | Layout                   : rectangular
#> 2026-12-21T06:15:55.981+00:00 | INFO     | Unit                     : auto
#> 2026-12-21T06:15:55.981+00:00 | INFO     | Step 1/7: Input validation and reading
#> 
#>   --------------------------------------------------
#>   >> Input Validation
#>   --------------------------------------------------
#> 2026-12-21T06:15:55.983+00:00 | INFO     | Tips                     : 50
#> 2026-12-21T06:15:55.983+00:00 | INFO     | Internal nodes           : 49
#> 2026-12-21T06:15:55.983+00:00 | INFO     | Edge lengths range       : 40.1579 to 2758.4006
#> 2026-12-21T06:15:55.984+00:00 | INFO     | Input validation passed
#> 2026-12-21T06:15:55.984+00:00 | INFO     | Timer 'input_reading': 2 ms
#> 2026-12-21T06:15:55.985+00:00 | INFO     | Step 2/7: Taxonomy parsing
#> 2026-12-21T06:15:55.985+00:00 | INFO     | Using rank-based taxonomy: phylum
#> 2026-12-21T06:15:55.991+00:00 | INFO     | Detected format          : GTDB
#> 2026-12-21T06:15:55.992+00:00 | INFO     | Groups found             : 5
#> 2026-12-21T06:15:55.992+00:00 | INFO     | Timer 'taxonomy_parsing': 7 ms
#> 2026-12-21T06:15:55.992+00:00 | INFO     | Step 3/7: MRCA computation and monophyly check
#> 2026-12-21T06:15:55.993+00:00 | INFO     | Checking monophyly and computing MRCA for each group...
#> 2026-12-21T06:15:55.995+00:00 | INFO     | Valid groups for collapse: 5 out of 5 total groups
#> 2026-12-21T06:15:55.996+00:00 | INFO     | Valid MRCA nodes         : 5
#> 2026-12-21T06:15:55.996+00:00 | INFO     | Timer 'mrca_computation': 4 ms
#> 2026-12-21T06:15:56.614+00:00 | INFO     | Step 4/7: Color generation
#> 2026-12-21T06:15:56.619+00:00 | INFO     | Color palette            : viridis
#> 2026-12-21T06:15:56.620+00:00 | INFO     | Step 5/7: Tree rendering
#> ! # Invaild edge matrix for <phylo>. A <tbl_df> is returned.
#> ! # Invaild edge matrix for <phylo>. A <tbl_df> is returned.
#> 2026-12-21T06:15:56.767+00:00 | INFO     | Collapsing 5 clades...
#> 2026-12-21T06:15:56.793+00:00 | INFO     | Clade collapse complete
#> 2026-12-21T06:15:56.793+00:00 | INFO     | Timer 'tree_rendering': 173 ms
#> 2026-12-21T06:15:56.794+00:00 | INFO     | Step 6/7: Timescale integration
#> 
#> ============================================================
#>                       Pipeline Complete
#> ============================================================
#> 2026-12-21T06:15:56.856+00:00 | INFO     |   Tips                        : 50
#> 2026-12-21T06:15:56.857+00:00 | INFO     |   Groups parsed               : 5
#> 2026-12-21T06:15:56.857+00:00 | INFO     |   Groups collapsed            : 5
#> 2026-12-21T06:15:56.857+00:00 | INFO     |   Singleton groups            : 0
#> 2026-12-21T06:15:56.857+00:00 | INFO     |   Skipped (non-monophyletic)  : 0
#> 2026-12-21T06:15:56.858+00:00 | INFO     |   Skipped (root/zero-tip)     : 0
#> 2026-12-21T06:15:56.858+00:00 | INFO     |   Taxonomy format             : GTDB
#> 2026-12-21T06:15:56.858+00:00 | INFO     |   Layout                      : rectangular
#> 2026-12-21T06:15:56.858+00:00 | INFO     |   Timescale                   : disabled
#> 2026-12-21T06:15:56.859+00:00 | INFO     | plot_timetree completed successfully
print(p)
```

![](publication_ready_files/figure-html/palette-1.png)

## Custom Color Mapping

``` r

# Custom color mapping for specific groups
p <- plot_timetree(example_tree, rank = "phylum",
                   taxonomy_format = "GTDB",
                   add_timescale = FALSE,
                   color_mapping = c("Proteobacteria" = "#E41A1C",
                                     "Firmicutes" = "#377EB8"))
#> 
#> ============================================================
#>            Rclade: Phylogenetic Tree Visualization
#> ============================================================
#> 2026-12-21T06:15:57.383+00:00 | INFO     | Starting plot_timetree pipeline
#> 2026-12-21T06:15:57.384+00:00 | INFO     | Tree input               : phylo object
#> 2026-12-21T06:15:57.384+00:00 | INFO     | Rank                     : phylum
#> 2026-12-21T06:15:57.384+00:00 | INFO     | Layout                   : rectangular
#> 2026-12-21T06:15:57.384+00:00 | INFO     | Unit                     : auto
#> 2026-12-21T06:15:57.385+00:00 | INFO     | Step 1/7: Input validation and reading
#> 
#>   --------------------------------------------------
#>   >> Input Validation
#>   --------------------------------------------------
#> 2026-12-21T06:15:57.386+00:00 | INFO     | Tips                     : 50
#> 2026-12-21T06:15:57.386+00:00 | INFO     | Internal nodes           : 49
#> 2026-12-21T06:15:57.386+00:00 | INFO     | Edge lengths range       : 40.1579 to 2758.4006
#> 2026-12-21T06:15:57.387+00:00 | INFO     | Input validation passed
#> 2026-12-21T06:15:57.387+00:00 | INFO     | Timer 'input_reading': 2 ms
#> 2026-12-21T06:15:57.387+00:00 | INFO     | Step 2/7: Taxonomy parsing
#> 2026-12-21T06:15:57.388+00:00 | INFO     | Using rank-based taxonomy: phylum
#> 2026-12-21T06:15:57.393+00:00 | INFO     | Detected format          : GTDB
#> 2026-12-21T06:15:57.394+00:00 | INFO     | Groups found             : 5
#> 2026-12-21T06:15:57.394+00:00 | INFO     | Timer 'taxonomy_parsing': 6 ms
#> 2026-12-21T06:15:57.394+00:00 | INFO     | Step 3/7: MRCA computation and monophyly check
#> 2026-12-21T06:15:57.395+00:00 | INFO     | Checking monophyly and computing MRCA for each group...
#> 2026-12-21T06:15:57.397+00:00 | INFO     | Valid groups for collapse: 5 out of 5 total groups
#> 2026-12-21T06:15:57.397+00:00 | INFO     | Valid MRCA nodes         : 5
#> 2026-12-21T06:15:57.397+00:00 | INFO     | Timer 'mrca_computation': 3 ms
#> 2026-12-21T06:15:57.398+00:00 | INFO     | Step 4/7: Color generation
#> 2026-12-21T06:15:57.399+00:00 | INFO     | Color palette            : viridis
#> 2026-12-21T06:15:57.400+00:00 | INFO     | Step 5/7: Tree rendering
#> ! # Invaild edge matrix for <phylo>. A <tbl_df> is returned.
#> ! # Invaild edge matrix for <phylo>. A <tbl_df> is returned.
#> 2026-12-21T06:15:57.490+00:00 | INFO     | Collapsing 5 clades...
#> 2026-12-21T06:15:57.516+00:00 | INFO     | Clade collapse complete
#> 2026-12-21T06:15:57.516+00:00 | INFO     | Timer 'tree_rendering': 116 ms
#> 2026-12-21T06:15:57.517+00:00 | INFO     | Step 6/7: Timescale integration
#> 
#> ============================================================
#>                       Pipeline Complete
#> ============================================================
#> 2026-12-21T06:15:57.569+00:00 | INFO     |   Tips                        : 50
#> 2026-12-21T06:15:57.569+00:00 | INFO     |   Groups parsed               : 5
#> 2026-12-21T06:15:57.569+00:00 | INFO     |   Groups collapsed            : 5
#> 2026-12-21T06:15:57.570+00:00 | INFO     |   Singleton groups            : 0
#> 2026-12-21T06:15:57.570+00:00 | INFO     |   Skipped (non-monophyletic)  : 0
#> 2026-12-21T06:15:57.570+00:00 | INFO     |   Skipped (root/zero-tip)     : 0
#> 2026-12-21T06:15:57.570+00:00 | INFO     |   Taxonomy format             : GTDB
#> 2026-12-21T06:15:57.571+00:00 | INFO     |   Layout                      : rectangular
#> 2026-12-21T06:15:57.571+00:00 | INFO     |   Timescale                   : disabled
#> 2026-12-21T06:15:57.571+00:00 | INFO     | plot_timetree completed successfully
print(p)
```

![](publication_ready_files/figure-html/custom_colors-1.png)

## Legend Placement

``` r

# Inside the plot (default)
p <- plot_timetree(example_tree, rank = "phylum",
                   taxonomy_format = "GTDB",
                   add_timescale = FALSE,
                   legend_position = c(0.05, 0.85))
#> 
#> ============================================================
#>            Rclade: Phylogenetic Tree Visualization
#> ============================================================
#> 2026-12-21T06:15:58.038+00:00 | INFO     | Starting plot_timetree pipeline
#> 2026-12-21T06:15:58.038+00:00 | INFO     | Tree input               : phylo object
#> 2026-12-21T06:15:58.038+00:00 | INFO     | Rank                     : phylum
#> 2026-12-21T06:15:58.039+00:00 | INFO     | Layout                   : rectangular
#> 2026-12-21T06:15:58.039+00:00 | INFO     | Unit                     : auto
#> 2026-12-21T06:15:58.039+00:00 | INFO     | Step 1/7: Input validation and reading
#> 
#>   --------------------------------------------------
#>   >> Input Validation
#>   --------------------------------------------------
#> 2026-12-21T06:15:58.040+00:00 | INFO     | Tips                     : 50
#> 2026-12-21T06:15:58.040+00:00 | INFO     | Internal nodes           : 49
#> 2026-12-21T06:15:58.041+00:00 | INFO     | Edge lengths range       : 40.1579 to 2758.4006
#> 2026-12-21T06:15:58.041+00:00 | INFO     | Input validation passed
#> 2026-12-21T06:15:58.042+00:00 | INFO     | Timer 'input_reading': 2 ms
#> 2026-12-21T06:15:58.042+00:00 | INFO     | Step 2/7: Taxonomy parsing
#> 2026-12-21T06:15:58.042+00:00 | INFO     | Using rank-based taxonomy: phylum
#> 2026-12-21T06:15:58.048+00:00 | INFO     | Detected format          : GTDB
#> 2026-12-21T06:15:58.048+00:00 | INFO     | Groups found             : 5
#> 2026-12-21T06:15:58.049+00:00 | INFO     | Timer 'taxonomy_parsing': 6 ms
#> 2026-12-21T06:15:58.049+00:00 | INFO     | Step 3/7: MRCA computation and monophyly check
#> 2026-12-21T06:15:58.049+00:00 | INFO     | Checking monophyly and computing MRCA for each group...
#> 2026-12-21T06:15:58.051+00:00 | INFO     | Valid groups for collapse: 5 out of 5 total groups
#> 2026-12-21T06:15:58.052+00:00 | INFO     | Valid MRCA nodes         : 5
#> 2026-12-21T06:15:58.052+00:00 | INFO     | Timer 'mrca_computation': 3 ms
#> 2026-12-21T06:15:58.052+00:00 | INFO     | Step 4/7: Color generation
#> 2026-12-21T06:15:58.054+00:00 | INFO     | Color palette            : viridis
#> 2026-12-21T06:15:58.054+00:00 | INFO     | Step 5/7: Tree rendering
#> ! # Invaild edge matrix for <phylo>. A <tbl_df> is returned.
#> ! # Invaild edge matrix for <phylo>. A <tbl_df> is returned.
#> 2026-12-21T06:15:58.144+00:00 | INFO     | Collapsing 5 clades...
#> 2026-12-21T06:15:58.170+00:00 | INFO     | Clade collapse complete
#> 2026-12-21T06:15:58.171+00:00 | INFO     | Timer 'tree_rendering': 116 ms
#> 2026-12-21T06:15:58.171+00:00 | INFO     | Step 6/7: Timescale integration
#> 
#> ============================================================
#>                       Pipeline Complete
#> ============================================================
#> 2026-12-21T06:15:58.223+00:00 | INFO     |   Tips                        : 50
#> 2026-12-21T06:15:58.224+00:00 | INFO     |   Groups parsed               : 5
#> 2026-12-21T06:15:58.224+00:00 | INFO     |   Groups collapsed            : 5
#> 2026-12-21T06:15:58.224+00:00 | INFO     |   Singleton groups            : 0
#> 2026-12-21T06:15:58.224+00:00 | INFO     |   Skipped (non-monophyletic)  : 0
#> 2026-12-21T06:15:58.225+00:00 | INFO     |   Skipped (root/zero-tip)     : 0
#> 2026-12-21T06:15:58.225+00:00 | INFO     |   Taxonomy format             : GTDB
#> 2026-12-21T06:15:58.225+00:00 | INFO     |   Layout                      : rectangular
#> 2026-12-21T06:15:58.225+00:00 | INFO     |   Timescale                   : disabled
#> 2026-12-21T06:15:58.226+00:00 | INFO     | plot_timetree completed successfully

# Standard positions
p <- plot_timetree(example_tree, rank = "phylum",
                   taxonomy_format = "GTDB",
                   add_timescale = FALSE,
                   legend_position = "right")
#> 
#> ============================================================
#>            Rclade: Phylogenetic Tree Visualization
#> ============================================================
#> 2026-12-21T06:15:58.227+00:00 | INFO     | Starting plot_timetree pipeline
#> 2026-12-21T06:15:58.227+00:00 | INFO     | Tree input               : phylo object
#> 2026-12-21T06:15:58.227+00:00 | INFO     | Rank                     : phylum
#> 2026-12-21T06:15:58.227+00:00 | INFO     | Layout                   : rectangular
#> 2026-12-21T06:15:58.228+00:00 | INFO     | Unit                     : auto
#> 2026-12-21T06:15:58.228+00:00 | INFO     | Step 1/7: Input validation and reading
#> 
#>   --------------------------------------------------
#>   >> Input Validation
#>   --------------------------------------------------
#> 2026-12-21T06:15:58.229+00:00 | INFO     | Tips                     : 50
#> 2026-12-21T06:15:58.229+00:00 | INFO     | Internal nodes           : 49
#> 2026-12-21T06:15:58.229+00:00 | INFO     | Edge lengths range       : 40.1579 to 2758.4006
#> 2026-12-21T06:15:58.230+00:00 | INFO     | Input validation passed
#> 2026-12-21T06:15:58.230+00:00 | INFO     | Timer 'input_reading': 2 ms
#> 2026-12-21T06:15:58.230+00:00 | INFO     | Step 2/7: Taxonomy parsing
#> 2026-12-21T06:15:58.231+00:00 | INFO     | Using rank-based taxonomy: phylum
#> 2026-12-21T06:15:58.236+00:00 | INFO     | Detected format          : GTDB
#> 2026-12-21T06:15:58.236+00:00 | INFO     | Groups found             : 5
#> 2026-12-21T06:15:58.237+00:00 | INFO     | Timer 'taxonomy_parsing': 6 ms
#> 2026-12-21T06:15:58.237+00:00 | INFO     | Step 3/7: MRCA computation and monophyly check
#> 2026-12-21T06:15:58.237+00:00 | INFO     | Checking monophyly and computing MRCA for each group...
#> 2026-12-21T06:15:58.239+00:00 | INFO     | Valid groups for collapse: 5 out of 5 total groups
#> 2026-12-21T06:15:58.240+00:00 | INFO     | Valid MRCA nodes         : 5
#> 2026-12-21T06:15:58.240+00:00 | INFO     | Timer 'mrca_computation': 3 ms
#> 2026-12-21T06:15:58.240+00:00 | INFO     | Step 4/7: Color generation
#> 2026-12-21T06:15:58.242+00:00 | INFO     | Color palette            : viridis
#> 2026-12-21T06:15:58.242+00:00 | INFO     | Step 5/7: Tree rendering
#> ! # Invaild edge matrix for <phylo>. A <tbl_df> is returned.
#> ! # Invaild edge matrix for <phylo>. A <tbl_df> is returned.
#> 2026-12-21T06:15:58.329+00:00 | INFO     | Collapsing 5 clades...
#> 2026-12-21T06:15:58.354+00:00 | INFO     | Clade collapse complete
#> 2026-12-21T06:15:58.355+00:00 | INFO     | Timer 'tree_rendering': 112 ms
#> 2026-12-21T06:15:58.355+00:00 | INFO     | Step 6/7: Timescale integration
#> 
#> ============================================================
#>                       Pipeline Complete
#> ============================================================
#> 2026-12-21T06:15:58.412+00:00 | INFO     |   Tips                        : 50
#> 2026-12-21T06:15:58.412+00:00 | INFO     |   Groups parsed               : 5
#> 2026-12-21T06:15:58.412+00:00 | INFO     |   Groups collapsed            : 5
#> 2026-12-21T06:15:58.412+00:00 | INFO     |   Singleton groups            : 0
#> 2026-12-21T06:15:58.413+00:00 | INFO     |   Skipped (non-monophyletic)  : 0
#> 2026-12-21T06:15:58.413+00:00 | INFO     |   Skipped (root/zero-tip)     : 0
#> 2026-12-21T06:15:58.413+00:00 | INFO     |   Taxonomy format             : GTDB
#> 2026-12-21T06:15:58.413+00:00 | INFO     |   Layout                      : rectangular
#> 2026-12-21T06:15:58.413+00:00 | INFO     |   Timescale                   : disabled
#> 2026-12-21T06:15:58.414+00:00 | INFO     | plot_timetree completed successfully
```

## Clade Labels

``` r

p <- plot_timetree(example_tree, rank = "phylum",
                   taxonomy_format = "GTDB",
                   add_timescale = FALSE,
                   show_clade_label = TRUE)
#> 
#> ============================================================
#>            Rclade: Phylogenetic Tree Visualization
#> ============================================================
#> 2026-12-21T06:15:58.503+00:00 | INFO     | Starting plot_timetree pipeline
#> 2026-12-21T06:15:58.504+00:00 | INFO     | Tree input               : phylo object
#> 2026-12-21T06:15:58.504+00:00 | INFO     | Rank                     : phylum
#> 2026-12-21T06:15:58.504+00:00 | INFO     | Layout                   : rectangular
#> 2026-12-21T06:15:58.504+00:00 | INFO     | Unit                     : auto
#> 2026-12-21T06:15:58.505+00:00 | INFO     | Step 1/7: Input validation and reading
#> 
#>   --------------------------------------------------
#>   >> Input Validation
#>   --------------------------------------------------
#> 2026-12-21T06:15:58.505+00:00 | INFO     | Tips                     : 50
#> 2026-12-21T06:15:58.506+00:00 | INFO     | Internal nodes           : 49
#> 2026-12-21T06:15:58.506+00:00 | INFO     | Edge lengths range       : 40.1579 to 2758.4006
#> 2026-12-21T06:15:58.507+00:00 | INFO     | Input validation passed
#> 2026-12-21T06:15:58.507+00:00 | INFO     | Timer 'input_reading': 2 ms
#> 2026-12-21T06:15:58.507+00:00 | INFO     | Step 2/7: Taxonomy parsing
#> 2026-12-21T06:15:58.507+00:00 | INFO     | Using rank-based taxonomy: phylum
#> 2026-12-21T06:15:58.513+00:00 | INFO     | Detected format          : GTDB
#> 2026-12-21T06:15:58.513+00:00 | INFO     | Groups found             : 5
#> 2026-12-21T06:15:58.514+00:00 | INFO     | Timer 'taxonomy_parsing': 6 ms
#> 2026-12-21T06:15:58.514+00:00 | INFO     | Step 3/7: MRCA computation and monophyly check
#> 2026-12-21T06:15:58.514+00:00 | INFO     | Checking monophyly and computing MRCA for each group...
#> 2026-12-21T06:15:58.516+00:00 | INFO     | Valid groups for collapse: 5 out of 5 total groups
#> 2026-12-21T06:15:58.517+00:00 | INFO     | Valid MRCA nodes         : 5
#> 2026-12-21T06:15:58.517+00:00 | INFO     | Timer 'mrca_computation': 3 ms
#> 2026-12-21T06:15:58.517+00:00 | INFO     | Step 4/7: Color generation
#> 2026-12-21T06:15:58.519+00:00 | INFO     | Color palette            : viridis
#> 2026-12-21T06:15:58.519+00:00 | INFO     | Step 5/7: Tree rendering
#> ! # Invaild edge matrix for <phylo>. A <tbl_df> is returned.
#> ! # Invaild edge matrix for <phylo>. A <tbl_df> is returned.
#> 2026-12-21T06:15:58.605+00:00 | INFO     | Collapsing 5 clades...
#> 2026-12-21T06:15:58.630+00:00 | INFO     | Clade collapse complete
#> 2026-12-21T06:15:58.631+00:00 | INFO     | Timer 'tree_rendering': 111 ms
#> 2026-12-21T06:15:58.634+00:00 | INFO     | Step 6/7: Timescale integration
#> 
#> ============================================================
#>                       Pipeline Complete
#> ============================================================
#> 2026-12-21T06:15:58.694+00:00 | INFO     |   Tips                        : 50
#> 2026-12-21T06:15:58.694+00:00 | INFO     |   Groups parsed               : 5
#> 2026-12-21T06:15:58.695+00:00 | INFO     |   Groups collapsed            : 5
#> 2026-12-21T06:15:58.695+00:00 | INFO     |   Singleton groups            : 0
#> 2026-12-21T06:15:58.695+00:00 | INFO     |   Skipped (non-monophyletic)  : 0
#> 2026-12-21T06:15:58.695+00:00 | INFO     |   Skipped (root/zero-tip)     : 0
#> 2026-12-21T06:15:58.696+00:00 | INFO     |   Taxonomy format             : GTDB
#> 2026-12-21T06:15:58.696+00:00 | INFO     |   Layout                      : rectangular
#> 2026-12-21T06:15:58.696+00:00 | INFO     |   Timescale                   : disabled
#> 2026-12-21T06:15:58.696+00:00 | INFO     | plot_timetree completed successfully
print(p)
```

![](publication_ready_files/figure-html/clade_labels-1.png)

## Taxonomy Quality Report

Before finalizing your figure, verify label parsing quality:

``` r

summarize_taxonomy_quality(example_tree$tip.label, format = "GTDB")
#> === Taxonomy Label Parsing Quality Report ===
#> Total labels: 50
#> Detected format: GTDB
#> 
#> Per-rank parse rates:
#>   kingdom        0.0% (0/50) 
#>   domain       100.0% (50/50) ====================
#>   phylum       100.0% (50/50) ====================
#>   class        100.0% (50/50) ====================
#>   order          0.0% (0/50) 
#>   family         0.0% (0/50) 
#>   genus          0.0% (0/50) 
#>   species        0.0% (0/50) 
#>   subspecies     0.0% (0/50) 
#> 
#> All labels parsed successfully.
```

## Batch Processing

Process multiple tree files at once:

``` r

batch_plot(input_dir = "trees/",
           output_dir = "figures/",
           pattern = "*.tre",
           rank = "phylum",
           taxonomy_format = "GTDB")
```

## Reproducibility

``` r

save_session_info("session_info.txt")
```

## References & Acknowledgments

Rclade builds on the **ggtree** and **deeptime** R packages. If you use
Rclade in published research, please cite Rclade along with these key
dependencies:

- Yu G, Smith DK, Zhu H, Guan Y, Lam TT-Y (2017). “ggtree: an R package
  for visualization and annotation of phylogenetic trees with their
  covariates and other associated data.” *Methods in Ecology and
  Evolution*, 8(1), 28-36. <doi:10.1111/2041-210X.12628>
- Gearty W (2025). “deeptime: an R package that facilitates highly
  customizable and reproducible visualizations of data over geological
  time intervals.” *Big Earth Data*. <doi:10.1080/20964471.2025.2537516>

The geological timescale data is based on the ICS International
Chronostratigraphic Chart 2023/02 (<https://stratigraphy.org/chart/>).
