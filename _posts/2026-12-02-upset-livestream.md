---
layout: post
title: "UpSet plots leave me feeling upset. What are alternatives? (CC443)"
blurb: "Bar plots, Venn diagrams, upset plots, and something possibly better"
author: "PD Schloss"
date: 2026-12-02 09:00
comments: false
youtube: Tbr09eW2IoA
start_hash: 
end_hash: 
---

The article discussed: https://www.nature.com/articles/s41564-026-02380-w

Related critique: https://youtu.be/MdBcEViU0YE

Sign up for a complimentary consultation to help me learn your needs: https://calendly.com/pat-riffomonas/30min
My newsletter: https://shop.riffomonas.org/youtube 
Recorded workshops: https://riffomonas.org/workshops/
If you want to cite this video: https://journals.asm.org/doi/10.1128/mra.01310-22

* packages: tidyverse, glue, patchwork, UpSetR

* functions: aes, annotate, as.data.frame, coord_cartesian, count, element_blank, element_text, expand_grid, fct_reorder, filter, geom_col, geom_line, geom_point, geom_rect, geom_text, ggplot, ggsave, glue, if_else, inner_join, label_number, labs, library, margin, mutate, paste, pivot_wider, plot_spacer, pull, read_csv, scale_color_identity, scale_color_viridis_c, scale_x_continuous, scale_y_continuous, select, str_split, summarize, theme, theme_classic, tibble, tolower, unique, unnest, upset

This work was supported, in part, by a grant from the National Institutes of Health (R25GM166785)

<iframe style="margin: 0 auto;display:block;" width="560" height="315" src="https://www.youtube.com/embed/{{ page.youtube }}" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>



```R
library(tidyverse)
library(glue)
library(patchwork)
library(UpSetR)

## get data and format x ----

groups <- c("Commensal", "Pathogen", "Probiotic")

d <- glue("https://raw.githubusercontent.com/emmamglass/ProbioticsAndWomensHealth/refs/heads/main/Figures/Fig2/Fig2B/{groups}_rxn_anno.csv") %>%
  read_csv(id = "group") %>%
  select(group, reaction = Reaction) %>%
  mutate(group = str_replace(group,
                             "https.*Fig2B/(.*)_rxn_anno.csv", "\\1"),
         reaction = tolower(reaction))



## original bar plots ----

panel_b <- d %>%
  count(group) %>%
  ggplot(aes(x = group, y = n,
             label = scales::label_number(big.mark = ",")(n))) +
  geom_col(width = 0.5, fill = "black") +
  # geom_text(vjust = -0.3, size = 8, size.unit = "pt") +
  geom_text(aes(y = n + 80), vjust = 0, size = 6, size.unit = "pt") +
  labs(x = NULL, y = "Number of unique\nreactions across GENREs") +
  scale_y_continuous(limits = c(0, 4600), expand = c(0, 0)) +
  theme_classic()

panel_c <- d %>%
  summarize(set = paste(group, collapse = "_", sep = ""), .by = reaction) %>%
  count(set) %>%
  filter(str_detect(set, "_")) %>%
  mutate(to_add = if_else(set == "Commensal_Pathogen_Probiotic", 0, 2383),
         n = n + to_add,
         set = fct_reorder(set, -n)) %>%
  ggplot(aes(x = set, y = n,
             label = scales::label_number(big.mark = ",")(n))) +
  geom_col(width = 0.5, fill = "black") +
  # geom_text(vjust = -0.3, size = 8, size.unit = "pt") +
  geom_text(aes(y = n + 80), vjust = 0, size = 6, size.unit = "pt") +
  labs(x = NULL, y = "Intersection size") +
  scale_y_continuous(limits = c(0, 4600), expand = c(0, 0)) +
  theme_classic()
  
panel_b + panel_c

ggsave("figure_2bc_bar.png", width = 4, height = 3)



## venn diagrams ----

group_labels <- d %>%
  count(group) %>%
  mutate(n = scales::label_number(big.mark = ",")(n),
         label = glue("{group}\n(N = {n})")) %>%
  pull(label)

set_n <- d %>%
  summarize(set = paste(group, collapse = "_", sep = ""), .by = reaction) %>%
  count(set) %>%
  pivot_wider(names_from = "set", values_from = "n")

tibble(x = c(-0.5, 0.5, 0),
       y = c(0.25, 0.25, -1),
       color = c("yellow", "blue", "green")) %>%
  ggplot(aes(x = x, y = y, color = color)) +
  geom_point(shape = 19, size = 60, alpha = 0.5) +
  annotate(
    geom = "text",
    x = c(-0.75, 0.75, 0, 0, -0.3, 0.3, 0),
    y = c(0.75, 0.75, -1.5, 0.5, -0.5, -0.5, -0.15),
    label = scales::label_number(big.mark = ",")(
      c(set_n$Commensal, set_n$Pathogen, set_n$Probiotic,
        set_n$Commensal_Pathogen, set_n$Commensal_Probiotic, set_n$Pathogen_Probiotic,
        set_n$Commensal_Pathogen_Probiotic)
    ),
    size = 8, size.unit = "pt"
  ) +
  annotate(
    geom = "text",
    x = c(-1.6, 1, -1.25), y = c(1.5, 1.4, -1.8), 
    label = group_labels,
    hjust = 0, lineheight = 0.8, size = 10, size.unit = "pt"
  ) +
  scale_color_identity() +
  coord_cartesian(xlim = c(-1.5, 1.5), ylim = c(-2.1, 1.5)) +
  theme(
    panel.grid = element_blank(),
    panel.background = element_blank(),
    axis.ticks = element_blank(),
    axis.text = element_blank(),
    axis.title = element_blank()
  )

ggsave("figure_2bc_venn.png", width = 4, height = 3)



## packaged upset plots ----

d %>%
  mutate(present = 1) %>%
  pivot_wider(names_from = group, values_from = present, values_fill = 0) %>%
  as.data.frame() %>%
  upset(order.by = "degree", decreasing = FALSE)

# ggsave("figure_2bc_upset.png", width = 4, height = 3)



## diy upset plots ----

group_counts <- d %>%
  count(group)

set_counts <- d %>%
  summarize(set = paste(group, collapse = "_"), .by = reaction) %>%
  count(set) %>%
  mutate(set = fct_reorder(set, -n))

all_combos <- expand_grid(group = group_counts$group, set = set_counts$set)

table <- set_counts %>%
  mutate(group = str_split(set, pattern = "_")) %>%
  unnest(group) %>%
  ggplot(aes(x = set, y = group, group = set)) +
  annotate(
    geom = "rect",
    xmin = 0.5,
    xmax = 7.5,
    ymin = c(0.5, 2.5),
    ymax = c(1.5, 3.5), fill = "gray90"
  ) +
  geom_point(data = all_combos, color = "gray60", size = 3) +
  geom_point(size = 3) +
  geom_line(size = 1) +
  labs(x = NULL, y = NULL) +
  coord_cartesian(xlim = c(0.5, 7.5), ylim = c(0.5, 3.5), expand = FALSE) +
  theme_classic() +
  theme(
    axis.line = element_blank(),
    axis.ticks = element_blank(),
    axis.text.x = element_blank(),
    axis.text.y = element_text(hjust = 0.5, margin = margin(l = -3, r = 4))
  )

top_bar <- set_counts %>%
  ggplot(aes(x = set, y = n, label = scales::label_number(big.mark = ",")(n))) +
  geom_col(width = 0.6, fill = "black") +
  geom_text(vjust = -0.4, size = 8, size.unit = "pt") +
  coord_cartesian(xlim = c(0.5, 7.5), ylim = c(0, 2800), expand = FALSE) +
  scale_x_discrete() +
  labs(x = NULL, y = "Intersection\nSize") +
  theme_classic() +
  theme(
    axis.ticks.x = element_blank(),
    axis.text.x = element_blank(),
    axis.title.y = element_text(margin = margin(r = -20))
  )

side_bar <- group_counts %>%
  ggplot(aes(x = n, y = group)) +
  geom_col(fill = "black", width = 0.6) +
  labs(x = "Set Size", y = NULL) +
  coord_cartesian(ylim = c(0.5, 3.5), xlim = c(0, 4500), expand = FALSE) +
  scale_x_continuous(transform = "reverse",
                     breaks = c(0, 2000, 4000)) +
  theme_classic() +
  theme(
    axis.ticks.y = element_blank(),
    axis.text.y = element_blank(),
    axis.line.y = element_blank(),
  )

(plot_spacer() + top_bar + side_bar + table) +
  plot_layout(nrow = 2, widths = c(0.5, 1), heights = c(0.5, 1),
              guides = "collect", axes = "collect", axis_titles = "collect") &
  theme(plot.margin = margin(2, 2, 2, 2))

ggsave("figure_2bc_diyupset.png", width = 4, height = 3)


## refactored upset plots ----

table_counts <- set_counts %>%
  mutate(group = str_split(set, pattern = "_")) %>%
  unnest(group) %>%
  inner_join(group_counts, by = "group") %>%
  mutate(group = glue("{group}\n(N = {n.y})")) %>%
  select(set, n = n.x, group)

all_combos <- expand_grid(group = unique(table_counts$group),
                          set = unique(table_counts$set))


table_counts %>%
  ggplot(aes(x = set, y = group, group = set, color = n)) +
  annotate(
    geom = "rect",
    xmin = 0.5,
    xmax = 7.5,
    ymin = c(0.5, 2.5),
    ymax = c(1.5, 3.5), fill = "gray90"
  ) +
  geom_point(data = all_combos, color = "gray60", size = 4) +
  geom_point(size = 4) +
  geom_line(size = 1.5) +
  geom_text(data = set_counts,
            aes(label = scales::label_number(big.mark = ",")(n)), y = 3.7,
            size = 8, size.unit = "pt", color = "black") +
  labs(x = NULL, y = NULL) +
  coord_cartesian(xlim = c(0.5, 7.5), ylim = c(0.5, 3.5),
                  expand = FALSE, clip = "off") +
  scale_color_viridis_c(direction = -1) +
  theme_classic() +
  theme(
    axis.line = element_blank(),
    axis.ticks = element_blank(),
    axis.text.x = element_blank(),
    axis.text.y = element_text(hjust = 0),
    plot.margin = margin(t = 20, r = 3, b = 3, l = 3),
    legend.position = "none"
  )

ggsave("figure_2bc_refactor.png", width = 4, height = 2)
```