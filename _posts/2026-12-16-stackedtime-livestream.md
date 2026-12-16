---
layout: post
title: "Creating alternatives to stacked bar plots for time series relative abundance data (CC447)"
blurb: "So many alternatives"
author: "PD Schloss"
date: 2026-12-16 09:00
comments: false
youtube: J5Dp43KaOGY
start_hash: 
end_hash: 
---

The article discussed: https://www.nature.com/articles/s41586-026-11243-7

Related critique: https://youtu.be/KWWTVVeClK8



Sign up for a complimentary consultation to help me learn your needs: https://calendly.com/pat-riffomonas/30min

My newsletter: https://shop.riffomonas.org/youtube 

Recorded workshops: https://riffomonas.org/workshops/

If you want to cite this video: https://journals.asm.org/doi/10.1128/mra.01310-22

* packages: tidyverse, readxl, ggtext

* functions: aes, annotate, arrange, as.numeric, bind_rows, coord_cartesian, download.file, element_blank, element_line, element_markdown, element_text, facet_wrap, factor, filter, geom_col, geom_jitter, geom_line, geom_richtext, geom_segment, geom_text, ggplot, ggsave, if_else, labs, library, margin, mean_se, mutate, paste, read_excel, rename_all, rep, scale_color_identity, scale_color_manual, scale_fill_manual, scale_x_continuous, select, stat_summary, sum, summarize, theme, theme_classic, tibble, unit



This work was supported, in part, by a grant from the National Institutes of Health (R25GM166785)



<iframe style="margin: 0 auto;display:block;" width="560" height="315" src="https://www.youtube.com/embed/{{ page.youtube }}" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>



```R
library(tidyverse)
library(readxl)
library(ggtext)

download.file(
  "https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-026-11243-7/MediaObjects/41586_2026_11243_MOESM5_ESM.xlsx",
  "figure_2.xlsx"
)

# recreate original (w/ tweaks)

data <- read_excel("figure_2.xlsx", sheet = "Fig2d") %>%
  rename_all(tolower) %>%
  select(id = sampleid, day, treatment, 
         replicate, genus, rel_abund = relabundance) %>%
  filter(treatment != "Inoculum") %>%
  mutate(replicate = as.numeric(replicate))

data_w_other <- data %>%
  summarize(rel_abund = 100 - sum(rel_abund),
            genus = "Others",
            .by = c("id", "day", "treatment", "replicate")) %>%
  bind_rows(data)


data_w_other %>%
  arrange(id) %>%
  mutate(x_position = if_else(treatment == "Uninfected", 
                              replicate, replicate + 5.5),
         genus = factor(genus,
                        levels = c("Olleya", "Alteromonas", "Others", "Cobetia",
                                   "Croceibacter", "Dokdonia", "Litoreibacter",
                                   "Pseudoalteromonas",
                                   "Yoonia-Loktanella", "Marinomonas"))) %>%
  ggplot(aes(x = x_position, y = rel_abund, fill = genus)) +
  geom_col() +
  geom_segment(
    data = tibble(x = c(0.55, 6.05), xend = c(5.45, 11), y = -3,
                  color = rep(c("#6998D0", "#D4A72B"))),
    aes(x = x, xend = xend, y = y, color = color), inherit.aes = FALSE,
    show.legend = FALSE, linewidth = 0.75
  )  +
  facet_wrap(~day, nrow = 1, scale = "free_x") +
  scale_color_identity() +
  scale_fill_manual(
    name = "Genus",
    values = c("Others" = "black", "Alteromonas" = "#E41A4A",
               "Cobetia" = "#3BB44A", "Croceibacter" = "#FFE109",
               "Dokdonia" = "#4F64AF", "Litoreibacter" = "#F3812E",
               "Marinomonas" = "#57C6EA", "Olleya" = "#863D96",
               "Pseudoalteromonas" = "#7F8035",
               "Yoonia-Loktanella" = "#C2D84E"),
    labels = c("Others" = "Others", "Alteromonas" = "*Alteromonas*",
               "Cobetia" = "*Cobetia*", "Croceibacter" = "*Croceibacter*",
               "Dokdonia" = "*Dokdonia*", "Litoreibacter" = "*Litoreibacter*",
               "Marinomonas" = "*Marinomonas*", "Olleya" = "*Olleya*",
               "Pseudoalteromonas" = "*Pseudoalteromonas*",
               "Yoonia-Loktanella" = "*Yoonia-Loktanella*")
  ) +
  coord_cartesian(ylim = c(0, 103), xlim = c(0.25, 11.25),
                  expand = FALSE, clip = "off") +
  labs(x = NULL, y = "Relative abundance (%)") +
  theme(
    legend.key.size = unit(10, "pt"),
    legend.key = element_blank(),
    legend.text = element_markdown(size = 8),
    legend.title = element_text(size = 8),
    axis.title.y = element_text(size = 8),
    axis.text.y = element_text(size = 8),
    axis.text.x = element_blank(),
    axis.ticks.x = element_blank(),
    axis.ticks.y = element_line(linewidth = 0.2),
    strip.text = element_text(margin = margin()),
    panel.grid.major.x = element_blank(),
    panel.grid.minor.x = element_blank(),
    plot.margin = margin(t = 3, r = 3, b = 10, l = 3)
  ) +
  annotate(
    geom = "text",
    x = 12,
    y = 106.5,
    label = "Day", hjust = 0, size = 8, size.unit = "pt",
    layout = 5
  ) +
  geom_richtext(data = tibble(x = 12, y = -3, day = 7),
                aes(x = x, y = y), inherit.aes = FALSE, hjust = 0,
                label.padding = unit(0, "pt"),
                label.margin = margin(),
                size = 3, label.color = NA,
                label = "<span style='color:#6998D0'>Uninfected</span>/<span style='color:#D4A72B'>Infected</span>")


ggsave("figure_2d_stacked.png", width = 7.5, height = 2.1)



# facet by infection status

data %>%
  filter(genus %in% c("Olleya", "Alteromonas", "Pseudoalteromonas",
                      "Yoonia-Loktanella", "Marinomonas")) %>%
  mutate(treatment = factor(treatment, 
                            levels = c("Uninfected", "Infected"))) %>%
  ggplot(aes(x = day, y = rel_abund, color = genus)) +
  geom_jitter(width = 0.1, alpha = 0.25, show.legend = FALSE) +
  facet_wrap(~treatment, nrow = 1, axes = "all_y", axis.labels = "margins") +
  stat_summary(geom = "line", fun.data = mean_se) +
  scale_color_manual(
    name = "Genus",
    values = c("Others" = "black", "Alteromonas" = "#E41A4A",
           "Cobetia" = "#3BB44A", "Croceibacter" = "#FFE109",
           "Dokdonia" = "#4F64AF", "Litoreibacter" = "#F3812E",
           "Marinomonas" = "#57C6EA", "Olleya" = "#863D96",
           "Pseudoalteromonas" = "#7F8035",
           "Yoonia-Loktanella" = "#C2D84E"),
    labels = c("Others" = "Others", "Alteromonas" = "*Alteromonas*",
           "Cobetia" = "*Cobetia*", "Croceibacter" = "*Croceibacter*",
           "Dokdonia" = "*Dokdonia*", "Litoreibacter" = "*Litoreibacter*",
           "Marinomonas" = "*Marinomonas*", "Olleya" = "*Olleya*",
           "Pseudoalteromonas" = "*Pseudoalteromonas*",
           "Yoonia-Loktanella" = "*Yoonia-Loktanella*")
    ) +
  scale_x_continuous(breaks = 1:7) +
  labs(x = "Day", y = "Relative abundance (%)") +
  coord_cartesian(ylim = c(-3, 100), xlim = c(0.75, 7.25), 
                  expand = FALSE, clip = "off") +
  theme_classic() +
  theme(
    legend.title = element_blank(),
    legend.text = element_markdown(size = 8),
    legend.key.height = unit(10, "pt"),
    axis.title = element_text(size = 8),
    axis.text = element_text(size =7),
    axis.line = element_line(linewidth = 0.2),
    axis.ticks = element_line(linewidth = 0.2),
    strip.background = element_blank()
  )

ggsave("figure_2d_jitter_treatment.png", width = 6, height = 2.1)




data %>%
  filter(genus %in% c("Olleya", "Alteromonas", "Pseudoalteromonas",
                      "Yoonia-Loktanella", "Marinomonas")) %>%
  mutate(treatment = factor(treatment, 
                            levels = c("Uninfected", "Infected"))) %>%
  ggplot(aes(x = day, y = rel_abund, color = genus,
             group = paste(replicate, genus))) +
  geom_line(linewidth = 0.1, alpha = 0.5) +
  # geom_jitter(width = 0.1, alpha = 0.25, show.legend = FALSE) +
  facet_wrap(~treatment, nrow = 1, axes = "all_y", axis.labels = "margins") +
  stat_summary(
    aes(group = genus), linewidth = 1,
    geom = "line", fun.data = mean_se) +
  scale_color_manual(
    name = "Genus",
    values = c("Others" = "black", "Alteromonas" = "#E41A4A",
               "Cobetia" = "#3BB44A", "Croceibacter" = "#FFE109",
               "Dokdonia" = "#4F64AF", "Litoreibacter" = "#F3812E",
               "Marinomonas" = "#57C6EA", "Olleya" = "#863D96",
               "Pseudoalteromonas" = "#7F8035",
               "Yoonia-Loktanella" = "#C2D84E"),
    labels = c("Others" = "Others", "Alteromonas" = "*Alteromonas*",
               "Cobetia" = "*Cobetia*", "Croceibacter" = "*Croceibacter*",
               "Dokdonia" = "*Dokdonia*", "Litoreibacter" = "*Litoreibacter*",
               "Marinomonas" = "*Marinomonas*", "Olleya" = "*Olleya*",
               "Pseudoalteromonas" = "*Pseudoalteromonas*",
               "Yoonia-Loktanella" = "*Yoonia-Loktanella*")
  ) +
  scale_x_continuous(breaks = 1:7) +
  labs(x = "Day", y = "Relative abundance (%)") +
  coord_cartesian(ylim = c(-3, 100), xlim = c(0.75, 7.25), 
                  expand = FALSE, clip = "off") +
  theme_classic() +
  theme(
    legend.title = element_blank(),
    legend.text = element_markdown(size = 8),
    legend.key.height = unit(10, "pt"),
    axis.title = element_text(size = 8),
    axis.text = element_text(size =7),
    axis.line = element_line(linewidth = 0.2),
    axis.ticks = element_line(linewidth = 0.2),
    strip.background = element_blank()
  )

ggsave("figure_2d_line_treatment.png", width = 6, height = 2.1)


# facet by genus

data %>%
  filter(genus %in% c("Olleya", "Alteromonas", "Pseudoalteromonas",
                      "Yoonia-Loktanella", "Marinomonas")) %>%
  mutate(treatment = factor(treatment, 
                            levels = c("Uninfected", "Infected")),
         genus = factor(genus,
                        levels = c("Marinomonas", "Olleya", "Alteromonas",
                                   "Yoonia-Loktanella", "Pseudoalteromonas"))) %>%
  ggplot(aes(x = day, y = rel_abund, color = treatment)) +
  geom_jitter(width = 0.1, alpha = 0.25, show.legend = FALSE) +
  stat_summary(geom = "line",
               fun.data = mean_se) +
  facet_wrap(~genus, nrow = 1) + #, axes = "all_y", axis.labels = "margins") +
  coord_cartesian(ylim = c(-3, 100), xlim = c(0.75, 7.25), 
                  expand = FALSE, clip = "off") +
  scale_x_continuous(breaks = 1:7) +
  scale_color_manual(
    name = NULL,
    values = c("Uninfected" = "#6998D0", "Infected" = "#D4A72B")
  ) +
  labs(x = "Day", y = "Relative abundance (%)") +
  theme_classic() +
  theme(
    strip.background = element_blank(),
    axis.line = element_line(linewidth = 0.2),
    axis.ticks = element_line(linewidth = 0.2),
    axis.text = element_text(size = 7),
    axis.title = element_text(size = 8),
    strip.text = element_text(face = "italic", size = 8),
    legend.text = element_text(size = 8),
    legend.key.height = unit(11, 'pt'),
    legend.key.width = unit(10, 'pt'),
    legend.position = "bottom",
    legend.justification = "right",
    legend.margin = margin(),
    legend.box.spacing = unit(0, "pt")
  )
  

ggsave("figure_2d_jitter_genus.png", width = 7.5, height = 2.1)





data %>%
  filter(genus %in% c("Olleya", "Alteromonas", "Pseudoalteromonas",
                      "Yoonia-Loktanella", "Marinomonas")) %>%
  mutate(treatment = factor(treatment, 
                            levels = c("Uninfected", "Infected")),
         genus = factor(genus,
                        levels = c("Marinomonas", "Olleya", "Alteromonas",
                                   "Yoonia-Loktanella", "Pseudoalteromonas"))) %>%
  ggplot(aes(x = day, y = rel_abund, color = treatment,
             group = paste(replicate, treatment))) +
  geom_line(linewidth = 0.1) +
  stat_summary(geom = "line", aes(group = treatment),
               linewidth = 1, 
               fun.data = mean_se) +
  facet_wrap(~genus, nrow = 1) + #, axes = "all_y", axis.labels = "margins") +
  coord_cartesian(ylim = c(-3, 100), xlim = c(0.75, 7.25), 
                  expand = FALSE, clip = "off") +
  scale_x_continuous(breaks = 1:7) +
  scale_color_manual(
    name = NULL,
    values = c("Uninfected" = "#6998D0", "Infected" = "#D4A72B"),
    guide = guide_legend(override.aes = list(linewidth = 0.5))
  ) +
  labs(x = "Day", y = "Relative abundance (%)") +
  theme_classic() +
  theme(
    strip.background = element_blank(),
    axis.line = element_line(linewidth = 0.2),
    axis.ticks = element_line(linewidth = 0.2),
    axis.text = element_text(size = 7),
    axis.title = element_text(size = 8),
    strip.text = element_text(face = "italic", size = 8),
    legend.text = element_text(size = 8),
    legend.key.height = unit(11, 'pt'),
    legend.key.width = unit(10, 'pt'),
    legend.position = "inside",
    legend.position.inside = c(0.95, 0.8),
    legend.margin = margin(),
    legend.box.spacing = unit(0, "pt"),
    legend.box.background = element_rect(),
    legend.box.margin = margin(2, 2, 2, 2)
  )


ggsave("figure_2d_line_genus.png", width = 7.5, height = 2.1)
```