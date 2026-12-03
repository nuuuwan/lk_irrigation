# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_19:16:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,701 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 19:16:31 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | -0.033 |  |
| 2026-12-03 19:14:23 | Baddegama (Gin Ganga) | 2.44 | 🟢 Normal | -0.044 |  |
| 2026-12-03 19:11:54 | Panadugama (Nilwala Ganga) | 5.35 | 🟡 Alert | 0.571 | 🔺 Rising |
| 2026-12-03 19:09:58 | Putupaula (Kalu Ganga) | 1.17 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-03 19:09:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.87 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-03 19:09:51 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.037 |  |
| 2026-12-03 19:09:09 | Thawalama (Gin Ganga) | 3.49 | 🟢 Normal | 1.126 | 🔺 Rising |
| 2026-12-03 19:08:49 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-03 19:08:44 | Katharagama (Menik Ganga) | 0.02 | 🟢 Normal | -0.037 |  |
| 2026-12-03 19:08:04 | Giriulla (Maha Oya) | 2.18 | 🟢 Normal | -0.009 |  |
| 2026-12-03 19:07:09 | Rathnapura (Kalu Ganga) | 1.86 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-03 19:07:02 | Hanwella (Kelani Ganga) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-03 19:07:00 | Holombuwa (Kelani Ganga) | 0.96 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-03 19:06:42 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-03 19:06:34 | Badalgama (Maha Oya) | 3.36 | 🟢 Normal | -0.028 |  |
| 2026-12-03 19:06:19 | Kithulgala (Kelani Ganga) | 2.05 | 🟢 Normal | 0.154 | 🔺 Rising |
| 2026-12-03 19:06:05 | Hanwella (Kelani Ganga) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-03 19:05:15 | Dunamale (Aththanagalu Oya) | 3.16 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-03 19:05:10 | Peradeniya (Mahaweli Ganga) | 2.71 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-03 19:04:55 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 19:04:24 | Manampitiya (Mahaweli Ganga) | 1.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 19:04:12 | Glencourse (Kelani Ganga) | 11.33 | 🟢 Normal | 0.360 | 🔺 Rising |
| 2026-12-03 19:03:53 | Thalgahagoda (Nilwala Ganga) | 1.42 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-03 19:03:46 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-03 19:02:47 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-03 19:02:23 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-03 19:02:22 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-03 19:02:19 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 19:02:18 | Siyambalanduwa (Heda Oya) | 1.24 | 🟢 Normal | 0.356 | 🔺 Rising |
| 2026-12-03 19:02:15 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-03 19:02:08 | Magura (Kalu Ganga) | 3.50 | 🟢 Normal | 32.400 | 🔺 Rising |
| 2026-12-03 19:02:05 | Horowpothana (Yan Oya) | 4.25 | 🟢 Normal | -0.073 |  |
| 2026-12-03 19:01:48 | Magura (Kalu Ganga) | 3.32 | 🟢 Normal | 32.400 | 🔺 Rising |
| 2026-12-03 19:01:40 | Ellagawa (Kalu Ganga) | 5.88 | 🟢 Normal | 0.000 |  |
| 2026-12-03 19:01:38 | Yaka Wewa (Ma Oya) | 0.92 | 🟢 Normal | -0.010 |  |
| 2026-12-03 19:01:37 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-03 19:01:24 | Pitabeddara (Nilwala Ganga) | 2.18 | 🟢 Normal | -0.040 |  |
| 2026-12-03 19:00:31 | Nakkala (Kumbukkan Oya) | 1.12 | 🟢 Normal | 0.124 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 19:11:54 | Panadugama (Nilwala Ganga) | 5.35 | 🟡 Alert | 0.571 | 🔺 Rising |
| 2026-12-03 19:03:53 | Thalgahagoda (Nilwala Ganga) | 1.42 | 🟡 Alert | 0.021 | 🔺 Rising |
| 2026-12-03 19:02:08 | Magura (Kalu Ganga) | 3.50 | 🟢 Normal | 32.400 | 🔺 Rising |
| 2026-12-03 19:09:09 | Thawalama (Gin Ganga) | 3.49 | 🟢 Normal | 1.126 | 🔺 Rising |
| 2026-12-03 19:04:12 | Glencourse (Kelani Ganga) | 11.33 | 🟢 Normal | 0.360 | 🔺 Rising |
| 2026-12-03 19:02:18 | Siyambalanduwa (Heda Oya) | 1.24 | 🟢 Normal | 0.356 | 🔺 Rising |
| 2026-12-03 19:06:19 | Kithulgala (Kelani Ganga) | 2.05 | 🟢 Normal | 0.154 | 🔺 Rising |
| 2026-12-03 19:00:31 | Nakkala (Kumbukkan Oya) | 1.12 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-03 19:05:10 | Peradeniya (Mahaweli Ganga) | 2.71 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-03 19:07:00 | Holombuwa (Kelani Ganga) | 0.96 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-03 19:05:15 | Dunamale (Aththanagalu Oya) | 3.16 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-03 19:08:49 | Thaldena (Mahaweli Ganga) | 0.66 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-03 19:07:09 | Rathnapura (Kalu Ganga) | 1.86 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-03 19:09:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.87 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-03 19:04:55 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 19:03:46 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-03 18:00:08 | Weraganthota (Mahaweli Ganga) | -1.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-03 19:04:24 | Manampitiya (Mahaweli Ganga) | 1.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 19:02:19 | Moraketiya (Walawe Ganga) | 1.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 19:06:42 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-03 19:09:58 | Putupaula (Kalu Ganga) | 1.17 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-03 19:01:37 | Moragaswewa (Deduru Oya) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-03 18:04:44 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-03 19:02:23 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-03 19:07:02 | Hanwella (Kelani Ganga) | 2.48 | 🟢 Normal | 0.000 |  |
| 2026-12-03 19:02:22 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-03 19:01:40 | Ellagawa (Kalu Ganga) | 5.88 | 🟢 Normal | 0.000 |  |
| 2026-12-03 19:02:15 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-03 19:08:04 | Giriulla (Maha Oya) | 2.18 | 🟢 Normal | -0.009 |  |
| 2026-12-03 19:01:38 | Yaka Wewa (Ma Oya) | 0.92 | 🟢 Normal | -0.010 |  |
| 2026-12-03 19:02:47 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-03 19:06:34 | Badalgama (Maha Oya) | 3.36 | 🟢 Normal | -0.028 |  |
| 2026-12-03 19:16:31 | Padiyathalawa (Maduru Oya) | 1.90 | 🟢 Normal | -0.033 |  |
| 2026-12-03 19:08:44 | Katharagama (Menik Ganga) | 0.02 | 🟢 Normal | -0.037 |  |
| 2026-12-03 19:09:51 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.037 |  |
| 2026-12-03 19:01:24 | Pitabeddara (Nilwala Ganga) | 2.18 | 🟢 Normal | -0.040 |  |
| 2026-12-03 19:14:23 | Baddegama (Gin Ganga) | 2.44 | 🟢 Normal | -0.044 |  |
| 2026-12-03 19:02:05 | Horowpothana (Yan Oya) | 4.25 | 🟢 Normal | -0.073 |  |
| 2026-12-03 18:03:03 | Thanthirimale (Malwathu Oya) | 2.32 | 🟢 Normal | -0.142 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)