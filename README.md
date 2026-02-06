
<!-- README.md is generated from README.Rmd. Please edit that file -->

# gh_actions_tracking

<!-- badges: start -->

<!-- badges: end -->

The goal of gh_actions_tracking is to track actions from the val.repo

``` r
library("gh")
user <- "pharmaR"
repo <- "val.repo"
```

[List
runs](https://docs.github.com/en/rest/actions/workflow-runs?apiVersion=2022-11-28#get-a-workflow-run)

``` r
Sys.setenv(GITHUB_API_URL = "https://api.github.com/repos/")
runs <- gh("/repos/{user}/{repo}/actions/runs", branch = "multiple_job", status = "completed", user = "pharmaR", repo = "val.repo")

actions <- sapply(runs$workflow_runs, function(x){simplify2array(x[c("jobs_url", "updated_at", "id", "run_number", "workflow_id")])})
a <- t(actions)
```

[Endpoint](https://docs.github.com/en/rest/actions/workflow-runs?apiVersion=2022-11-28#get-a-workflow-run)

    #> Running gh query ■■■■■■■■■■■■■■■■■■■■■ 67% | ETA: 2s
    #> Warning in cbind(jobs_m, job = jobs_n, page = page): number of rows of result
    #> is not a multiple of vector length (arg 2)
    #> 
    #> Attaching package: 'dplyr'
    #> 
    #> The following objects are masked from 'package:stats':
    #> 
    #>     filter, lag
    #> 
    #> The following objects are masked from 'package:base':
    #> 
    #>     intersect, setdiff, setequal, union
    #> 
    #> Joining with `by = join_by(name)`

![](README_files/figure-gfm/pressure-1.png)<!-- -->

``` r
s |> 
  anti_join(small) |> 
  summarise(.by = job_id, t = sum(time_s)) |> 
  ggplot() + 
  geom_jitter(aes(t, "job"), width = 0) +
  geom_vline(xintercept = 30*60)
#> Joining with `by = join_by(name)`
```

![](README_files/figure-gfm/unnamed-chunk-3-1.png)<!-- -->

<figure>
<img src="README_files/figure-gfm/pressure2-1.png"
alt="Time in seconds spend on a job" />
<figcaption aria-hidden="true">Time in seconds spend on a
job</figcaption>
</figure>

``` r
s |> 
  mutate(job_id = fct_reorder(job_id, time_s, .fun = sum)) |>
  ggplot() + 
  geom_col(aes(x = job_id, y = time_s, fill = name)) +
  geom_hline(yintercept = 30*60) +
  coord_cartesian(expand = c(bottom = FALSE)) +
  theme(axis.text.x = element_blank(), 
        axis.line.x = element_blank(), 
        panel.grid.major.x = element_blank(),
        legend.position = "inside",
        legend.position.inside = c(0.2, 0.5))
```

![](README_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->
