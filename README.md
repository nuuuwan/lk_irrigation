# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_21:08:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,962 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **32** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 21:08:35 | Rathnapura (Kalu Ganga) | 2.77 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-30 21:08:34 | Thaldena (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.055 |  |
| 2026-12-30 21:08:19 | Hanwella (Kelani Ganga) | 1.30 | 🟢 Normal | -0.037 |  |
| 2026-12-30 21:07:22 | Manampitiya (Mahaweli Ganga) | 3.61 | 🟡 Alert | 0.000 |  |
| 2026-12-30 21:06:35 | Norwood (Kelani Ganga) | 1.07 | 🟢 Normal | -0.030 |  |
| 2026-12-30 21:06:02 | Panadugama (Nilwala Ganga) | 3.14 | 🟢 Normal | -0.009 |  |
| 2026-12-30 21:05:15 | Baddegama (Gin Ganga) | 1.48 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-30 21:05:04 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 21:04:44 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.091 |  |
| 2026-12-30 21:04:26 | Thawalama (Gin Ganga) | 2.36 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-30 21:04:17 | Dunamale (Aththanagalu Oya) | 1.14 | 🟢 Normal | -0.014 |  |
| 2026-12-30 21:03:57 | Moraketiya (Walawe Ganga) | 3.34 | 🟡 Alert | -0.407 |  |
| 2026-12-30 21:03:55 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 21:03:48 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-30 21:03:36 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.167 |  |
| 2026-12-30 21:03:32 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | -0.035 |  |
| 2026-12-30 21:03:29 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | -0.040 |  |
| 2026-12-30 21:03:24 | Urawa (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 21:03:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | -0.020 |  |
| 2026-12-30 21:02:41 | Badalgama (Maha Oya) | 2.62 | 🟢 Normal | -0.051 |  |
| 2026-12-30 21:02:33 | Katharagama (Menik Ganga) | 0.84 | 🟢 Normal | -0.023 |  |
| 2026-12-30 21:02:24 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-30 21:02:20 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | -0.010 |  |
| 2026-12-30 21:02:01 | Horowpothana (Yan Oya) | 3.14 | 🟢 Normal | 0.000 |  |
| 2026-12-30 21:01:57 | Siyambalanduwa (Heda Oya) | 1.82 | 🟢 Normal | -0.010 |  |
| 2026-12-30 21:01:55 | Ellagawa (Kalu Ganga) | 5.51 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-30 21:01:54 | Nakkala (Kumbukkan Oya) | 1.79 | 🟢 Normal | -0.061 |  |
| 2026-12-30 21:01:40 | Magura (Kalu Ganga) | 2.20 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 21:01:35 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 21:01:29 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 21:01:09 | Thanamalwila (Kirindi Oya) | 1.83 | 🟢 Normal | -0.020 |  |
| 2026-12-30 21:01:07 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 21:07:22 | Manampitiya (Mahaweli Ganga) | 3.61 | 🟡 Alert | 0.000 |  |
| 2026-12-30 21:03:57 | Moraketiya (Walawe Ganga) | 3.34 | 🟡 Alert | -0.407 |  |
| 2026-12-30 18:04:20 | Weraganthota (Mahaweli Ganga) | 0.59 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-30 21:05:15 | Baddegama (Gin Ganga) | 1.48 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-30 21:02:24 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-30 21:01:55 | Ellagawa (Kalu Ganga) | 5.51 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-30 21:03:48 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-30 21:04:26 | Thawalama (Gin Ganga) | 2.36 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-30 20:06:55 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-30 21:08:35 | Rathnapura (Kalu Ganga) | 2.77 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-30 21:01:40 | Magura (Kalu Ganga) | 2.20 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 21:03:24 | Urawa (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 19:03:13 | Wellawaya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 21:01:35 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 21:01:29 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 21:02:01 | Horowpothana (Yan Oya) | 3.14 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:04:37 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-30 21:05:04 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 21:03:55 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 21:06:02 | Panadugama (Nilwala Ganga) | 3.14 | 🟢 Normal | -0.009 |  |
| 2026-12-30 20:01:26 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-30 21:01:57 | Siyambalanduwa (Heda Oya) | 1.82 | 🟢 Normal | -0.010 |  |
| 2026-12-30 21:02:20 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | -0.010 |  |
| 2026-12-30 21:04:17 | Dunamale (Aththanagalu Oya) | 1.14 | 🟢 Normal | -0.014 |  |
| 2026-12-30 21:03:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | -0.020 |  |
| 2026-12-30 21:01:07 | Kuda Oya (Kirindi Oya) | 1.71 | 🟢 Normal | -0.020 |  |
| 2026-12-30 21:01:09 | Thanamalwila (Kirindi Oya) | 1.83 | 🟢 Normal | -0.020 |  |
| 2026-12-30 18:01:10 | Thanthirimale (Malwathu Oya) | 1.47 | 🟢 Normal | -0.021 |  |
| 2026-12-30 21:02:33 | Katharagama (Menik Ganga) | 0.84 | 🟢 Normal | -0.023 |  |
| 2026-12-30 21:06:35 | Norwood (Kelani Ganga) | 1.07 | 🟢 Normal | -0.030 |  |
| 2026-12-30 21:03:32 | Giriulla (Maha Oya) | 1.27 | 🟢 Normal | -0.035 |  |
| 2026-12-30 21:08:19 | Hanwella (Kelani Ganga) | 1.30 | 🟢 Normal | -0.037 |  |
| 2026-12-30 21:03:29 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | -0.040 |  |
| 2026-12-30 21:02:41 | Badalgama (Maha Oya) | 2.62 | 🟢 Normal | -0.051 |  |
| 2026-12-30 21:08:34 | Thaldena (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.055 |  |
| 2026-12-30 17:05:29 | Galgamuwa (Mee Oya) | 0.56 | 🟢 Normal | -0.060 |  |
| 2026-12-30 21:01:54 | Nakkala (Kumbukkan Oya) | 1.79 | 🟢 Normal | -0.061 |  |
| 2026-12-30 21:04:44 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.091 |  |
| 2026-12-30 21:03:36 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.167 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)