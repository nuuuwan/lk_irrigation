# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_15:11:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,545 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 15:11:51 | Panadugama (Nilwala Ganga) | 4.94 | 🟢 Normal | -0.019 |  |
| 2026-12-03 15:10:55 | Baddegama (Gin Ganga) | 2.55 | 🟢 Normal | -0.019 |  |
| 2026-12-03 15:09:12 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | -0.107 |  |
| 2026-12-03 15:08:53 | Thalgahagoda (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:08:23 | Kithulgala (Kelani Ganga) | 1.55 | 🟢 Normal | -0.248 |  |
| 2026-12-03 15:08:21 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | -0.010 |  |
| 2026-12-03 15:06:56 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:06:11 | Thanthirimale (Malwathu Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:06:06 | Glencourse (Kelani Ganga) | 10.21 | 🟢 Normal | -0.049 |  |
| 2026-12-03 15:05:40 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | -0.009 |  |
| 2026-12-03 15:05:37 | Giriulla (Maha Oya) | 2.28 | 🟢 Normal | -0.047 |  |
| 2026-12-03 15:05:32 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | 0.275 | 🔺 Rising |
| 2026-12-03 15:05:19 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 15:05:10 | Magura (Kalu Ganga) | 2.62 | 🟢 Normal | -0.176 |  |
| 2026-12-03 15:04:28 | Pitabeddara (Nilwala Ganga) | 1.75 | 🟢 Normal | 0.200 | 🔺 Rising |
| 2026-12-03 15:04:26 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:04:23 | Thaldena (Mahaweli Ganga) | 0.37 | 🟢 Normal | -0.098 |  |
| 2026-12-03 15:04:18 | Ellagawa (Kalu Ganga) | 5.72 | 🟢 Normal | -0.060 |  |
| 2026-12-03 15:04:05 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:03:54 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-03 15:03:45 | Badalgama (Maha Oya) | 3.51 | 🟢 Normal | -0.061 |  |
| 2026-12-03 15:03:32 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 15:03:07 | Putupaula (Kalu Ganga) | 1.13 | 🟢 Normal | -0.019 |  |
| 2026-12-03 15:02:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.70 | 🟢 Normal | -0.030 |  |
| 2026-12-03 15:02:32 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-03 15:02:32 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:02:31 | Hanwella (Kelani Ganga) | 2.57 | 🟢 Normal | -0.090 |  |
| 2026-12-03 15:02:06 | Manampitiya (Mahaweli Ganga) | 1.99 | 🟢 Normal | -0.040 |  |
| 2026-12-03 15:02:00 | Moraketiya (Walawe Ganga) | 1.27 | 🟢 Normal | -0.131 |  |
| 2026-12-03 15:01:58 | Weraganthota (Mahaweli Ganga) | -1.70 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-03 15:01:55 | Horowpothana (Yan Oya) | 4.56 | 🟢 Normal | -0.065 |  |
| 2026-12-03 15:01:45 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | -0.020 |  |
| 2026-12-03 15:01:44 | Dunamale (Aththanagalu Oya) | 3.15 | 🟢 Normal | -0.051 |  |
| 2026-12-03 15:01:39 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:01:37 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:01:35 | Rathnapura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.030 |  |
| 2026-12-03 15:01:24 | Yaka Wewa (Ma Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:01:19 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:01:12 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-03 15:01:02 | Thanthirimale (Malwathu Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-03 14:55:27 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 15:05:32 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | 0.275 | 🔺 Rising |
| 2026-12-03 15:04:28 | Pitabeddara (Nilwala Ganga) | 1.75 | 🟢 Normal | 0.200 | 🔺 Rising |
| 2026-12-03 15:01:58 | Weraganthota (Mahaweli Ganga) | -1.70 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-03 15:05:19 | Urawa (Nilwala Ganga) | 1.02 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 15:03:32 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-03 15:04:26 | Nakkala (Kumbukkan Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:02:32 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:01:24 | Yaka Wewa (Ma Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:06:56 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:01:19 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:01:39 | Siyambalanduwa (Heda Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:04:05 | Holombuwa (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:06:11 | Thanthirimale (Malwathu Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:01:37 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:08:53 | Thalgahagoda (Nilwala Ganga) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-03 15:05:40 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | -0.009 |  |
| 2026-12-03 15:08:21 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | -0.010 |  |
| 2026-12-03 15:03:54 | Kuda Oya (Kirindi Oya) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-03 15:02:32 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-03 15:01:12 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-03 15:11:51 | Panadugama (Nilwala Ganga) | 4.94 | 🟢 Normal | -0.019 |  |
| 2026-12-03 15:10:55 | Baddegama (Gin Ganga) | 2.55 | 🟢 Normal | -0.019 |  |
| 2026-12-03 15:03:07 | Putupaula (Kalu Ganga) | 1.13 | 🟢 Normal | -0.019 |  |
| 2026-12-03 15:01:45 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | -0.020 |  |
| 2026-12-03 15:01:35 | Rathnapura (Kalu Ganga) | 1.82 | 🟢 Normal | -0.030 |  |
| 2026-12-03 15:02:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.70 | 🟢 Normal | -0.030 |  |
| 2026-12-03 15:02:06 | Manampitiya (Mahaweli Ganga) | 1.99 | 🟢 Normal | -0.040 |  |
| 2026-12-03 15:05:37 | Giriulla (Maha Oya) | 2.28 | 🟢 Normal | -0.047 |  |
| 2026-12-03 15:06:06 | Glencourse (Kelani Ganga) | 10.21 | 🟢 Normal | -0.049 |  |
| 2026-12-03 15:01:44 | Dunamale (Aththanagalu Oya) | 3.15 | 🟢 Normal | -0.051 |  |
| 2026-12-03 15:04:18 | Ellagawa (Kalu Ganga) | 5.72 | 🟢 Normal | -0.060 |  |
| 2026-12-03 15:03:45 | Badalgama (Maha Oya) | 3.51 | 🟢 Normal | -0.061 |  |
| 2026-12-03 15:01:55 | Horowpothana (Yan Oya) | 4.56 | 🟢 Normal | -0.065 |  |
| 2026-12-03 15:02:31 | Hanwella (Kelani Ganga) | 2.57 | 🟢 Normal | -0.090 |  |
| 2026-12-03 15:04:23 | Thaldena (Mahaweli Ganga) | 0.37 | 🟢 Normal | -0.098 |  |
| 2026-12-03 15:09:12 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | -0.107 |  |
| 2026-12-03 15:02:00 | Moraketiya (Walawe Ganga) | 1.27 | 🟢 Normal | -0.131 |  |
| 2026-12-03 15:05:10 | Magura (Kalu Ganga) | 2.62 | 🟢 Normal | -0.176 |  |
| 2026-12-03 15:08:23 | Kithulgala (Kelani Ganga) | 1.55 | 🟢 Normal | -0.248 |  |

## River Water Level Charts by Station

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)