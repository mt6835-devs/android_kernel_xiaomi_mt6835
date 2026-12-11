# SIA PA object

COMPILE_TO_MODULE = y
PLATFORM_TYPE = mtk
EXTRA_CFLAGS += $(call cc-option,-Wno-date-time,)


snd-soc-sipa-objs := \
		sipa.o \
		sipa_regmap.o \
		sipa_aux_dev_if.o \
		sipa_91xx.o \
		sipa_parameter.o

snd-soc-sipa-tuning-objs := sipa_tuning_misc.o

ifeq ($(PLATFORM_TYPE),qcom_elite)
snd-soc-sipa-tuning-objs += sipa_afe.o
endif

ifeq ($(PLATFORM_TYPE),mtk)
snd-soc-sipa-tuning-objs += sipa_tuning_if.o # sipa_tuning_if_dev.o # sia81xx_ipi.o
endif

ifeq ($(PLATFORM_TYPE),qcom_spf)
snd-soc-sipa-tuning-objs += sipa_tuning_if.o # sipa_tuning_if_dev.o # sia81xx_ipi.o
endif

ifeq ($(CONFIG_SND_SOC_SIPA_81XX),m)
EXTRA_CFLAGS += -DSIPA_COMPILE_TO_MODULE
endif
obj-$(CONFIG_SND_SOC_SIPA_81XX) += snd-soc-sipa.o
obj-$(CONFIG_SND_SOC_SIPA_TUNING) += snd-soc-sipa-tuning.o

