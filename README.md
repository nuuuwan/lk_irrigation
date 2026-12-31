# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_10:21:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,429 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 10:21:23 | Manampitiya (Mahaweli Ganga) | 2.98 | 🟢 Normal | -0.060 |  |
| 2026-12-31 10:17:16 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:15:41 | Weraganthota (Mahaweli Ganga) | -0.55 | 🟢 Normal | 0.170 | 🔺 Rising |
| 2026-12-31 10:15:33 | Baddegama (Gin Ganga) | 2.23 | 🟢 Normal | -0.037 |  |
| 2026-12-31 10:09:59 | Peradeniya (Mahaweli Ganga) | 1.92 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-31 10:09:17 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:09:05 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:08:37 | Dunamale (Aththanagalu Oya) | 0.99 | 🟢 Normal | -0.009 |  |
| 2026-12-31 10:06:11 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.159 |  |
| 2026-12-31 10:05:59 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:05:59 | Putupaula (Kalu Ganga) | 0.73 | 🟢 Normal | -0.077 |  |
| 2026-12-31 10:05:58 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-31 10:05:55 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.059 |  |
| 2026-12-31 10:05:50 | Badalgama (Maha Oya) | 2.33 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:05:47 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.049 |  |
| 2026-12-31 10:05:04 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | -0.030 |  |
| 2026-12-31 10:04:50 | Thanamalwila (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:04:26 | Rathnapura (Kalu Ganga) | 1.71 | 🟢 Normal | -0.061 |  |
| 2026-12-31 10:04:06 | Panadugama (Nilwala Ganga) | 3.27 | 🟢 Normal | -0.022 |  |
| 2026-12-31 10:03:47 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | -0.021 |  |
| 2026-12-31 10:03:39 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:03:37 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:53 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:50 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-12-31 10:02:50 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:45 | Hanwella (Kelani Ganga) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-31 10:02:42 | Thaldena (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:34 | Giriulla (Maha Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:12 | Siyambalanduwa (Heda Oya) | 1.54 | 🟢 Normal | -0.049 |  |
| 2026-12-31 10:02:03 | Kithulgala (Kelani Ganga) | 1.10 | 🟢 Normal | -0.101 |  |
| 2026-12-31 10:02:02 | Horowpothana (Yan Oya) | 2.88 | 🟢 Normal | -0.095 |  |
| 2026-12-31 10:01:56 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | -0.051 |  |
| 2026-12-31 10:01:52 | Moragaswewa (Deduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:01:34 | Thanthirimale (Malwathu Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:01:33 | Moraketiya (Walawe Ganga) | 2.35 | 🟢 Normal | -0.359 |  |
| 2026-12-31 10:01:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.02 | 🟢 Normal | -0.031 |  |
| 2026-12-31 10:01:10 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-31 10:01:09 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 10:15:41 | Weraganthota (Mahaweli Ganga) | -0.55 | 🟢 Normal | 0.170 | 🔺 Rising |
| 2026-12-31 10:09:59 | Peradeniya (Mahaweli Ganga) | 1.92 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-31 10:01:10 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-31 10:05:58 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-31 10:02:50 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:01:52 | Moragaswewa (Deduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:17:16 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:34 | Giriulla (Maha Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:05:59 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:03:39 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:42 | Thaldena (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:53 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:05:50 | Badalgama (Maha Oya) | 2.33 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:09:05 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:01:34 | Thanthirimale (Malwathu Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:09:17 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:14:42 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:04:50 | Thanamalwila (Kirindi Oya) | 1.64 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:08:37 | Dunamale (Aththanagalu Oya) | 0.99 | 🟢 Normal | -0.009 |  |
| 2026-12-31 10:01:09 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-12-31 10:02:50 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-12-31 10:02:45 | Hanwella (Kelani Ganga) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-31 10:03:47 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | -0.021 |  |
| 2026-12-31 10:04:06 | Panadugama (Nilwala Ganga) | 3.27 | 🟢 Normal | -0.022 |  |
| 2026-12-31 10:05:04 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | -0.030 |  |
| 2026-12-31 10:01:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.02 | 🟢 Normal | -0.031 |  |
| 2026-12-31 10:15:33 | Baddegama (Gin Ganga) | 2.23 | 🟢 Normal | -0.037 |  |
| 2026-12-31 10:02:12 | Siyambalanduwa (Heda Oya) | 1.54 | 🟢 Normal | -0.049 |  |
| 2026-12-31 10:05:47 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.049 |  |
| 2026-12-31 10:01:56 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | -0.051 |  |
| 2026-12-31 10:05:55 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.059 |  |
| 2026-12-31 10:21:23 | Manampitiya (Mahaweli Ganga) | 2.98 | 🟢 Normal | -0.060 |  |
| 2026-12-31 10:04:26 | Rathnapura (Kalu Ganga) | 1.71 | 🟢 Normal | -0.061 |  |
| 2026-12-31 10:05:59 | Putupaula (Kalu Ganga) | 0.73 | 🟢 Normal | -0.077 |  |
| 2026-12-31 10:02:02 | Horowpothana (Yan Oya) | 2.88 | 🟢 Normal | -0.095 |  |
| 2026-12-31 10:02:03 | Kithulgala (Kelani Ganga) | 1.10 | 🟢 Normal | -0.101 |  |
| 2026-12-31 10:06:11 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.159 |  |
| 2026-12-31 10:01:33 | Moraketiya (Walawe Ganga) | 2.35 | 🟢 Normal | -0.359 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)