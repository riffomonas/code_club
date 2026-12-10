---
layout: post
title: "Recreating and improving a Sankey diagram from Nature Microbiology (CC445)"
blurb: "Rolling our own Sankey chart"
author: "PD Schloss"
date: 2026-12-09 09:00
comments: false
youtube: IQ5toX_Jf00
start_hash: 
end_hash: 
---

The article discussed: https://www.nature.com/articles/s41564-026-02467-4

Related critique: https://youtu.be/lHE9cmbNRR0


Sign up for a complimentary consultation to help me learn your needs: https://calendly.com/pat-riffomonas/30min

My newsletter: https://shop.riffomonas.org/youtube 

Recorded workshops: https://riffomonas.org/workshops/

If you want to cite this video: https://journals.asm.org/doi/10.1128/mra.01310-22

* packages: tidyverse, readxl, ggalluvial, ggforce

* functions: aes, arrange, as.character, as.numeric, bind_rows, case_when, coord_cartesian, desc, download.file, element_text, element_blank, factor, fct_reorder, filter, geom_bspline, geom_line, geom_path, geom_rect, geom_segment, geom_text, ggplot, ggsave, labs, library, margin, mean, mutate, n, pivot_longer, read_excel, rename, rename_all, rep, scale_color_manual, scale_fill_manual, str_remove, summarize, theme, tibble



This work was supported, in part, by a grant from the National Institutes of Health (R25GM166785)

<iframe style="margin: 0 auto;display:block;" width="560" height="315" src="https://www.youtube.com/embed/{{ page.youtube }}" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>



```R
library(tidyverse)
library(readxl)

# library(ggalluvial)
# library(ggforce)


# Get data and format ----

download.file(
  "https://static-content.springer.com/esm/art%3A10.1038%2Fs41564-026-02467-4/MediaObjects/41564_2026_2467_MOESM2_ESM.xlsx",
  "source_data.xlsx"
)

data <- read_excel("source_data.xlsx", sheet = "Fig 5C-H", skip = 1) %>%
  pivot_longer(-c(Virus, Variant), names_to = "bnab", values_to = "ic80") %>%
  rename_all(tolower) %>%
  mutate(bnab = str_remove(bnab, "\\s?_ic80"),
         ic80_bin = case_when(ic80 >= 25 ~ ">25",
                              ic80 >= 10 ~ "10-25",
                              ic80 >= 1 ~ "1-10",
                              ic80 >= 0.1 ~ "0.1-1",
                              ic80 >= 0 ~ "<0.1"),
         ic80_bin = factor(ic80_bin, 
                           levels = c(">25", "10-25", "1-10",
                                      "0.1-1", "<0.1"))) %>%
  filter(virus %in% c("V703_2372", "V703_0860") &
           variant %in% c("D279A", "D279G", "D279Y", "N276I", "N276T")) %>%
  mutate(virus_variant = factor(paste(virus, variant, sep = "\n"),
                                levels = c("V703_0860\nN276T", "V703_0860\nN276I",
                                           "V703_2372\nD279Y", "V703_2372\nD279G",
                                           "V703_2372\nD279A"))) %>%
  mutate(mean_ic80 = mean(ic80), .by = bnab) %>%
  mutate(bnab = fct_reorder(bnab, mean_ic80),
         index = 1:n()) %>%
  select(-mean_ic80)


data %>%
  ggplot(aes(x = 1, y = as.numeric(virus_variant),
             xend = 2, yend = as.numeric(bnab), color = ic80_bin)) +
  geom_segment()

data %>%
  mutate(index = 1:40,
         bnab_index = as.numeric(bnab),
         vv_index = as.numeric(virus_variant)) %>%
  pivot_longer(cols = c(bnab_index, vv_index)) %>%
  ggplot(aes(x = name, y = as.numeric(value), group = index)) +
    geom_path()


# Create toy version ----

tibble(
  vv = rep(1:5, each = 8),
  bnab = rep(1:8, times = 5),
  index = 1:40
) %>%
  pivot_longer(-index) %>%
  mutate(name = factor(name, levels = c("vv", "bnab"))) %>%
  ggplot(aes(x = name, y = value, group = index)) +
  geom_line()

tibble(x = c(1, 1.5, 1.5, 2),
       y = c(1, 1, 2, 2)) %>%
  ggplot(aes(x = x, y = y)) +
  geom_line() +
  ggforce::geom_bspline()

  
vv_sep <- 1
bnab_sep <- 0.57

tibble(
  vv = rep(1:5, each = 8),
  bnab = rep(1:8, times = 5),
  index = 1:40) %>%
  mutate(
    vv_ypos_1 = (vv - 1) * (8 + vv_sep) + 0:7,
    vv_ypos_2 = vv_ypos_1,
    bnab_ypos_1 = (bnab - 1) * (5 + bnab_sep) + 0:4,
    bnab_ypos_2 = bnab_ypos_1
  ) %>%
  pivot_longer(c(vv_ypos_1, vv_ypos_2, bnab_ypos_2, bnab_ypos_1),
               values_to = "y") %>%
  mutate(x = case_when(name == "vv_ypos_1" ~ 1,
                       name == "vv_ypos_2" ~ 1.5,
                       name == "bnab_ypos_2" ~ 1.5,
                       name == "bnab_ypos_1" ~ 2)) %>%
  ggplot(aes(x = x, y = y, group = index, color = as.character(vv))) +
  ggforce::geom_bspline(show.legend = FALSE)



# Apply to real data ----

vv_sep <- 1
bnab_sep <- 0.57


dodged_data <- data %>%
  arrange(virus_variant, desc(ic80_bin), bnab) %>%
  mutate(
    vv_ypos_1 = (as.numeric(virus_variant) - 1) * (8 + vv_sep) + 0:7,
    vv_ypos_2 = vv_ypos_1) %>%
  arrange(bnab, desc(ic80_bin), virus_variant) %>%
    mutate(
    bnab_ypos_1 = (as.numeric(bnab) - 1) * (5 + bnab_sep) + 0:4,
    bnab_ypos_2 = bnab_ypos_1
  ) %>%
  pivot_longer(c(vv_ypos_1, vv_ypos_2, bnab_ypos_2, bnab_ypos_1),
               values_to = "y") %>%
  mutate(x = case_when(name == "vv_ypos_1" ~ 1,
                       name == "vv_ypos_2" ~ 1.5,
                       name == "bnab_ypos_2" ~ 1.5,
                       name == "bnab_ypos_1" ~ 2))

left_label <- dodged_data %>%
  filter(name == "vv_ypos_1") %>%
  summarize(y = mean(y), .by = virus_variant) %>%
  mutate(x = 0.9, hjust = 0.5) %>%
  rename(label = virus_variant)

right_label <- dodged_data %>%
  filter(name == "bnab_ypos_1") %>%
  summarize(y = mean(y), .by = bnab) %>%
  mutate(x = 2.125, hjust = 0.5) %>%
  rename(label = bnab)

labels <- bind_rows(left_label, right_label)


left_box <- dodged_data %>%
  filter(name == "vv_ypos_1") %>%
  summarize(ymin = min(y) - 0.5, ymax = max(y) + 0.5, .by = virus_variant) %>%
  mutate(xmin = 0.8, xmax = 1) %>%
  rename(label = virus_variant)

right_box <- dodged_data %>%
  filter(name == "bnab_ypos_1") %>%
  summarize(ymin = min(y) - 0.5, ymax = max(y) + 0.5, .by = bnab) %>%
  mutate(xmin = 2, xmax = 2.25) %>%
  rename(label = bnab)

boxes <- bind_rows(left_box, right_box)

dodged_data %>%
  mutate(index = fct_reorder(as.character(index), -ic80)) %>%
  ggplot(aes(x = x, y = y, group = index, color = ic80_bin)) +
  ggforce::geom_bspline(show.legend = FALSE, linewidth = 1.75) +
  geom_rect(data = boxes,
            aes(xmin = xmin, xmax = xmax, ymin = ymin, ymax = ymax,
                fill = label), color = "black", linewidth = 0.2,
            inherit.aes = FALSE, show.legend = FALSE) +
  geom_text(data = labels,
            aes(x = x, y = y, label = label, hjust = hjust, color = label),
            size = 6, size.unit = "pt",
            inherit.aes = FALSE, show.legend = FALSE) +
  labs(title = "Toggling (pos. 276/279)") +
  scale_color_manual(
    values = c(">25" = "#fee5d9", "10-25" = "#fcae91", "1-10" = "#fb6a4a",
      "0.1-1" = "#de2d26", "<0.1" = "#a50f15",
      "VRC07-523LS" = "white", "N6" = "white", "1-18" = "white"),
    na.value = "black") +
  scale_fill_manual(
    values = c(
      "V703_0860\nN276T" = "#1b9e77", "V703_0860\nN276I" = "#1b9e77",
      "V703_2372\nD279Y" = "#d95f02", "V703_2372\nD279G" = "#d95f02",
      "V703_2372\nD279A" = "#d95f02", 
      "1-18" = "#404040", "N6" = "#5D5D5D", "CH235.12" = "#8C8C8C", 
      "VRC01.23LS" = "#B4B4B4", "3BNC117" = "#A1A1A1",
      "VRC07-523LS" = "#767676", "VRC_CH31" = "#C7C7C7", 
      "VRC01" = "#D9D9D9" 
    )
  ) +
  coord_cartesian(expand = FALSE, clip = "off") +
  theme(axis.title = element_blank(),
        axis.text = element_blank(),
        axis.ticks = element_blank(),
        panel.grid = element_blank(),
        panel.background = element_blank(),
        plot.title = element_text(hjust = 0.5, size = 8),
        plot.margin = margin(t = 5, r = 2, l = 2, b = 5))

ggsave("figure_5c.png", width = 3.75, height = 2.5)
```