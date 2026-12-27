# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_21:12:14-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,282 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 21:12:14 | Panadugama (Nilwala Ganga) | 3.21 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:10:03 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:09:14 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:07:59 | Glencourse (Kelani Ganga) | 8.87 | 🟢 Normal | -0.048 |  |
| 2026-12-27 21:07:27 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:07:15 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | 0.176 | 🔺 Rising |
| 2026-12-27 21:07:03 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:07:01 | Rathnapura (Kalu Ganga) | 3.10 | 🟢 Normal | 0.774 | 🔺 Rising |
| 2026-12-27 21:07:00 | Padiyathalawa (Maduru Oya) | 1.21 | 🟢 Normal | -0.009 |  |
| 2026-12-27 21:06:52 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | -0.348 |  |
| 2026-12-27 21:05:50 | Giriulla (Maha Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:05:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.58 | 🟢 Normal | 0.220 | 🔺 Rising |
| 2026-12-27 21:05:38 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:05:24 | Deraniyagala (Kelani Ganga) | 1.42 | 🟢 Normal | 0.977 | 🔺 Rising |
| 2026-12-27 21:05:23 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:05:19 | Baddegama (Gin Ganga) | 1.33 | 🟢 Normal | -0.022 |  |
| 2026-12-27 21:05:15 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:05:05 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:04:35 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | -0.041 |  |
| 2026-12-27 21:04:09 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:04:05 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:03:44 | Manampitiya (Mahaweli Ganga) | 2.21 | 🟢 Normal | -0.061 |  |
| 2026-12-27 21:03:44 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:03:42 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:03:32 | Thawalama (Gin Ganga) | 2.60 | 🟢 Normal | -0.092 |  |
| 2026-12-27 21:03:29 | Dunamale (Aththanagalu Oya) | 1.10 | 🟢 Normal | -0.020 |  |
| 2026-12-27 21:03:11 | Siyambalanduwa (Heda Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-27 21:02:55 | Panadugama (Nilwala Ganga) | 3.21 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:02:46 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:02:33 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.067 |  |
| 2026-12-27 21:02:25 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-27 21:01:52 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:01:22 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.131 |  |
| 2026-12-27 21:01:10 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.232 | 🔺 Rising |
| 2026-12-27 21:00:50 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | -0.011 |  |
| 2026-12-27 21:00:49 | Magura (Kalu Ganga) | 2.58 | 🟢 Normal | 0.208 | 🔺 Rising |
| 2026-12-27 21:00:24 | Nakkala (Kumbukkan Oya) | 1.33 | 🟢 Normal | -0.011 |  |
| 2026-12-27 21:00:18 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 21:05:24 | Deraniyagala (Kelani Ganga) | 1.42 | 🟢 Normal | 0.977 | 🔺 Rising |
| 2026-12-27 21:07:01 | Rathnapura (Kalu Ganga) | 3.10 | 🟢 Normal | 0.774 | 🔺 Rising |
| 2026-12-27 21:01:10 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.232 | 🔺 Rising |
| 2026-12-27 21:05:47 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.58 | 🟢 Normal | 0.220 | 🔺 Rising |
| 2026-12-27 21:00:49 | Magura (Kalu Ganga) | 2.58 | 🟢 Normal | 0.208 | 🔺 Rising |
| 2026-12-27 21:07:15 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | 0.176 | 🔺 Rising |
| 2026-12-27 21:02:25 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-27 18:00:31 | Thanthirimale (Malwathu Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 21:05:23 | Kithulgala (Kelani Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:02:35 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:00:18 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:01:52 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:05:50 | Giriulla (Maha Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:04:05 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 18:01:45 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:05:15 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:12:14 | Panadugama (Nilwala Ganga) | 3.21 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:05:38 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:05:05 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:07:27 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:02:46 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:09:14 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:10:03 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:03:44 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:07:03 | Thanamalwila (Kirindi Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-27 21:07:00 | Padiyathalawa (Maduru Oya) | 1.21 | 🟢 Normal | -0.009 |  |
| 2026-12-27 21:03:11 | Siyambalanduwa (Heda Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-27 19:05:17 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-27 21:00:24 | Nakkala (Kumbukkan Oya) | 1.33 | 🟢 Normal | -0.011 |  |
| 2026-12-27 21:00:50 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | -0.011 |  |
| 2026-12-27 21:03:29 | Dunamale (Aththanagalu Oya) | 1.10 | 🟢 Normal | -0.020 |  |
| 2026-12-27 21:05:19 | Baddegama (Gin Ganga) | 1.33 | 🟢 Normal | -0.022 |  |
| 2026-12-27 21:04:35 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | -0.041 |  |
| 2026-12-27 21:07:59 | Glencourse (Kelani Ganga) | 8.87 | 🟢 Normal | -0.048 |  |
| 2026-12-27 21:03:44 | Manampitiya (Mahaweli Ganga) | 2.21 | 🟢 Normal | -0.061 |  |
| 2026-12-27 21:02:33 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.067 |  |
| 2026-12-27 21:03:32 | Thawalama (Gin Ganga) | 2.60 | 🟢 Normal | -0.092 |  |
| 2026-12-27 21:01:22 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.131 |  |
| 2026-12-27 21:06:52 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | -0.348 |  |

## River Water Level Charts by Station

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)