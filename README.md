# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_11:23:14-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,468 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **21** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 11:23:14 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-31 11:11:36 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | -0.032 |  |
| 2026-12-31 11:11:02 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-31 11:10:28 | Thalgahagoda (Nilwala Ganga) | 0.53 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-31 11:08:46 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 11:07:21 | Moragaswewa (Deduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-31 11:06:23 | Norwood (Kelani Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-31 11:06:21 | Padiyathalawa (Maduru Oya) | 1.44 | 🟢 Normal | -0.009 |  |
| 2026-12-31 11:06:17 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | -0.009 |  |
| 2026-12-31 11:05:58 | Peradeniya (Mahaweli Ganga) | 1.85 | 🟢 Normal | -0.075 |  |
| 2026-12-31 11:05:51 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | -0.070 |  |
| 2026-12-31 11:05:40 | Thawalama (Gin Ganga) | 1.67 | 🟢 Normal | -0.030 |  |
| 2026-12-31 11:05:25 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.123 |  |
| 2026-12-31 11:05:22 | Panadugama (Nilwala Ganga) | 3.25 | 🟢 Normal | -0.020 |  |
| 2026-12-31 11:05:04 | Thanamalwila (Kirindi Oya) | 1.63 | 🟢 Normal | -0.010 |  |
| 2026-12-31 11:04:42 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.00 | 🟢 Normal | -0.019 |  |
| 2026-12-31 11:04:32 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-31 11:04:05 | Thaldena (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-31 11:03:34 | Giriulla (Maha Oya) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-31 11:03:34 | Badalgama (Maha Oya) | 2.32 | 🟢 Normal | -0.010 |  |
| 2026-12-31 11:03:34 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 11:03:13 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.324 | 🔺 Rising |
| 2026-12-31 11:01:16 | Weraganthota (Mahaweli Ganga) | -0.46 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-31 11:10:28 | Thalgahagoda (Nilwala Ganga) | 0.53 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-31 11:02:44 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-31 11:04:32 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-31 11:07:21 | Moragaswewa (Deduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-31 11:03:04 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-31 11:02:46 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 11:23:14 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-31 11:03:12 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-31 11:02:09 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-31 11:11:02 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-31 11:08:46 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 11:06:21 | Padiyathalawa (Maduru Oya) | 1.44 | 🟢 Normal | -0.009 |  |
| 2026-12-31 11:06:17 | Kuda Oya (Kirindi Oya) | 1.64 | 🟢 Normal | -0.009 |  |
| 2026-12-31 11:04:05 | Thaldena (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-31 11:06:23 | Norwood (Kelani Ganga) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-31 11:03:34 | Giriulla (Maha Oya) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-31 11:05:04 | Thanamalwila (Kirindi Oya) | 1.63 | 🟢 Normal | -0.010 |  |
| 2026-12-31 11:01:24 | Thanthirimale (Malwathu Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-31 11:01:52 | Nakkala (Kumbukkan Oya) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-31 11:03:34 | Badalgama (Maha Oya) | 2.32 | 🟢 Normal | -0.010 |  |
| 2026-12-31 11:03:34 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | -0.011 |  |
| 2026-12-31 11:04:42 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.00 | 🟢 Normal | -0.019 |  |
| 2026-12-31 11:05:22 | Panadugama (Nilwala Ganga) | 3.25 | 🟢 Normal | -0.020 |  |
| 2026-12-31 11:00:30 | Siyambalanduwa (Heda Oya) | 1.52 | 🟢 Normal | -0.021 |  |
| 2026-12-31 11:05:40 | Thawalama (Gin Ganga) | 1.67 | 🟢 Normal | -0.030 |  |
| 2026-12-31 11:11:36 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | -0.032 |  |
| 2026-12-31 11:03:13 | Hanwella (Kelani Ganga) | 1.04 | 🟢 Normal | -0.040 |  |
| 2026-12-31 11:02:47 | Ellagawa (Kalu Ganga) | 5.38 | 🟢 Normal | -0.059 |  |
| 2026-12-31 11:02:39 | Rathnapura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.062 |  |
| 2026-12-31 11:05:51 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | -0.070 |  |
| 2026-12-31 11:02:06 | Manampitiya (Mahaweli Ganga) | 2.93 | 🟢 Normal | -0.074 |  |
| 2026-12-31 11:05:58 | Peradeniya (Mahaweli Ganga) | 1.85 | 🟢 Normal | -0.075 |  |
| 2026-12-31 10:02:02 | Horowpothana (Yan Oya) | 2.88 | 🟢 Normal | -0.095 |  |
| 2026-12-31 11:03:03 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.101 |  |
| 2026-12-31 11:05:25 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.123 |  |
| 2026-12-31 10:06:11 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.159 |  |
| 2026-12-31 11:01:21 | Moraketiya (Walawe Ganga) | 2.19 | 🟢 Normal | -0.161 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)