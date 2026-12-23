---
layout: post
title: "Creating a chord diagram and heatmap from the same data with R's ggplot2 (CC449"
blurb: "Less yuck."
author: "PD Schloss"
date: 2026-12-23 09:00
comments: false
youtube: QFfa5Q6u7g8
start_hash: 
end_hash: 
---

The article discussed: https://www.nature.com/articles/s41586-026-11236-6

Related critique: https://youtu.be/N8vKwBuR6qc

Sign up for a complimentary consultation to help me learn your needs: https://calendly.com/pat-riffomonas/30min

My newsletter: https://shop.riffomonas.org/youtube 

Recorded workshops: https://riffomonas.org/workshops/

If you want to cite this video: https://journals.asm.org/doi/10.1128/mra.01310-22

* packages: tidyverse, ggtext, ggforce

* functions: aes, arrange, as.numeric, bind_rows, coord_radial, element_blank, element_markdown, element_text, expand_grid, facet_wrap, factor, fct_reorder, filter, full_join, geom_bezier0, geom_rect, geom_richtext, geom_text, geom_tile, ggplot, ggsave, guide_legend, if_else, labs, library, list, mutate, paste, pivot_longer, read_csv, rep, replace_na, scale_color_gradient, scale_fill_gradient, scale_fill_identity, scale_linewidth, sort, theme, tibble, unique, and unit



This work was supported, in part, by a grant from the National Institutes of Health (R25GM166785)



<iframe style="margin: 0 auto;display:block;" width="560" height="315" src="https://www.youtube.com/embed/{{ page.youtube }}" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>



```R
library(tidyverse)
library(ggforce)
library(ggtext)

adj_matrix <- read_csv("https://riffomonas.org/code_club/assets/data/2026-12-23-adj_matrix.csv")

kd <- unique(c(adj_matrix$source, adj_matrix$target)) %>% sort()


tibble(x = c(0, 10, 20, 1, 20.5, 40), y = c(1, 0, 1, 1, 0, 1),
       arc = c(1, 1, 1, 2, 2, 2)) %>%
  ggplot(aes(x = x, y= y, group = arc)) +
  geom_bezier0() +
  coord_radial(thetalim = c(0, 360), rlim = c(0, 1), expand = FALSE)


tiles <- tibble(
  label = kd,
  xmin = 20 * 0:17 - 0.5,
  xmax = xmin + 16 + 1,
  ymin = 1,
  ymax = 1.1,
  fill = rep(c("gray30", "gray80"), 9),
  angle = 360 * (18:1) / 18
)


adj_matrix %>%
  mutate(source = factor(source, levels = kd),
         target = factor(target, levels = kd),
         arc = paste(source, target, type, sep = "-"),
         arc = fct_reorder(arc, value),
         source_x = 20 * (as.numeric(source) - 1) + as.numeric(target) - 2,
         target_x = 20 * (as.numeric(target) - 1) + as.numeric(source) - 1,
         mid_x = (source_x + target_x) / 2,
         value = replace_na(value, 0),
         type = factor(type, 
                       levels = c("same", "opp"),
                       labels = c("Overlap of DEGs that were<br>expressed in the *same* direction",
                                  "Overlap of DEGs that were<br>expressed in the *opposite* direction"))) %>%
  filter(value != 0) %>%
  pivot_longer(cols = c(source_x, target_x, mid_x), values_to = "x") %>%
  arrange(source, target, x) %>%
  mutate(y = if_else(name == "mid_x", 0, 1)) %>%
  ggplot(aes(x = x, y = y, group = arc, color = value, linewidth = value)) +
  geom_bezier0() +
  geom_rect(data = tiles,
            aes(xmin = xmin, xmax = xmax, ymin = ymin, ymax = ymax,
                fill = fill),
            inherit.aes = FALSE) +
  geom_text(data = tiles,
            aes(x = (xmax + xmin) / 2, y = (ymax + ymin) / 2, label = label,
                angle = angle),
            color = rep(c("white", "black"), 18),
            size = 6, size.unit = "pt", fontface = "italic",
            inherit.aes = FALSE) +
  facet_wrap(~type, nrow = 1) +
  coord_radial(thetalim = c(0, 360), rlim = c(0, 1), expand = FALSE,
               start = -1.7 * pi / 36) +
  scale_linewidth(name = "Number of\nshared DEGs",
                  breaks = c(1, 10, 20, 30, 40, 50),
                  limits = c(1, 50),
                  range = c(0.1, 1.2),
                  guide = guide_legend(override.aes = list(
                    color = c("#DCEAF7", "#C2D7EC", "#A2C0DF", "#7FA8D1", "#5B94C5", "#2E80B8")
                  ))) +
  scale_color_gradient(low = "#deebf7", high = "#2c7fb8",
                       limits = c(1, 50),
                       guide = "none") +
  scale_fill_identity() + 
  theme(
    panel.grid = element_blank(),
    panel.background = element_blank(),
    axis.ticks = element_blank(),
    axis.text = element_blank(),
    axis.title = element_blank(),
    panel.spacing.x = unit(-10, "pt"),
    strip.text = element_markdown(margin = margin(b = -10)),
    strip.clip = "off",
    strip.background = element_blank(),
    legend.key.height = unit(10, 'pt'),
    legend.title = element_text(size = 8, hjust = 0.5),
    legend.text = element_text(size = 8),
    legend.box.spacing = unit(0, "pt")
  )
  

ggsave("figure_1d_chord.png", width = 8, height = 4)



expand_grid(source = kd, target = kd) %>%
  filter(source < target) %>%
  bind_rows(same = ., opp = ., .id = "type") %>%
  full_join(., adj_matrix, by = c("type", "source", "target")) %>%
  mutate(value = replace_na(value, 0),
         source = factor(source, levels = kd),
         target = factor(target, levels = rev(kd)),
         type = factor(type, 
                       levels = c("same", "opp"))) %>%
  ggplot(aes(x= source, y = target, fill = value)) +
  geom_tile(color = "black", linewidth = 0.1) +
  facet_wrap(~type, nrow = 1) +
  labs(x = NULL, y = NULL) +
  scale_fill_gradient(name = "Number of\nshared DEGs",
                      low = "white", high = "#2c7fb8",
                      limits = c(0, 50)) +
  geom_richtext(
    data = tibble(x = c(12, 12), y = c(14, 14),
                  label = c("Overlap of DEGs that<br>were expressed in the<br>*same* direction",
                            "Overlap of DEGs that<br>were expressed in the<br>*opposite* direction"),
                  type = factor(c("same", "opp"))),
    aes(x = x, y = y, label = label), inherit.aes = FALSE,
    label.colour = NA) +
  theme(
    panel.grid = element_blank(),
    panel.background = element_blank(),
    axis.ticks = element_blank(),
    axis.text.x = element_text(angle = 45, hjust = 1),
    axis.title = element_blank(),
    strip.text = element_blank(),
    strip.clip = "off",
    strip.background = element_blank(),
    legend.key.height = unit(10, 'pt'),
    legend.title = element_text(size = 8, hjust = 0.5),
    legend.text = element_text(size = 8),
    legend.box.spacing = unit(0, "pt")
  )

ggsave("figure_1d_heat.png", width = 8, height = 4)
```