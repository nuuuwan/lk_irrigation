# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_17:19:08-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,957 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 17:19:08 | Weraganthota (Mahaweli Ganga) | -1.08 | 🟢 Normal | -0.053 |  |
| 2026-12-19 17:16:35 | Dunamale (Aththanagalu Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-19 17:13:00 | Urawa (Nilwala Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:12:03 | Urawa (Nilwala Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:10:55 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.095 |  |
| 2026-12-19 17:10:22 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | -0.009 |  |
| 2026-12-19 17:09:46 | Baddegama (Gin Ganga) | 1.04 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-19 17:08:40 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | -0.013 |  |
| 2026-12-19 17:08:21 | Badalgama (Maha Oya) | 2.64 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:06:52 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:06:39 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:06:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | -0.048 |  |
| 2026-12-19 17:06:11 | Manampitiya (Mahaweli Ganga) | 2.56 | 🟢 Normal | -0.019 |  |
| 2026-12-19 17:05:27 | Panadugama (Nilwala Ganga) | 3.64 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-19 17:05:23 | Glencourse (Kelani Ganga) | 9.71 | 🟢 Normal | -0.032 |  |
| 2026-12-19 17:05:18 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-19 17:05:08 | Ellagawa (Kalu Ganga) | 4.77 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:04:43 | Wellawaya (Kirindi Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:04:32 | Putupaula (Kalu Ganga) | 0.36 | 🟢 Normal | -0.020 |  |
| 2026-12-19 17:04:30 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:03:15 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:03:06 | Thaldena (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-19 17:02:52 | Pitabeddara (Nilwala Ganga) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 17:02:52 | Siyambalanduwa (Heda Oya) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:02:43 | Hanwella (Kelani Ganga) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-19 17:02:38 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:02:17 | Galgamuwa (Mee Oya) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-19 17:02:05 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:02:05 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-19 17:01:53 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:01:48 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-19 17:01:43 | Thanthirimale (Malwathu Oya) | 1.98 | 🟢 Normal | -0.020 |  |
| 2026-12-19 17:01:33 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:01:28 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:01:24 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:01:16 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:01:08 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-19 17:00:50 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:00:43 | Padiyathalawa (Maduru Oya) | 1.09 | 🟢 Normal | -0.068 |  |
| 2026-12-19 17:00:39 | Magura (Kalu Ganga) | 1.28 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 17:03:06 | Thaldena (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-19 17:05:27 | Panadugama (Nilwala Ganga) | 3.64 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-19 17:01:48 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.047 | 🔺 Rising |
| 2026-12-19 17:02:05 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-19 17:09:46 | Baddegama (Gin Ganga) | 1.04 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-19 17:02:52 | Pitabeddara (Nilwala Ganga) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 17:04:43 | Wellawaya (Kirindi Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:03:15 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:01:16 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:04:30 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:01:53 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:01:24 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:00:39 | Magura (Kalu Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:02:05 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:05:08 | Ellagawa (Kalu Ganga) | 4.77 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:06:39 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:02:52 | Siyambalanduwa (Heda Oya) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:02:38 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:08:21 | Badalgama (Maha Oya) | 2.64 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:00:50 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:01:28 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:13:00 | Urawa (Nilwala Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:06:52 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:01:33 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-19 17:10:22 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | -0.009 |  |
| 2026-12-19 17:05:18 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-19 17:02:43 | Hanwella (Kelani Ganga) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-19 17:02:17 | Galgamuwa (Mee Oya) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-19 17:01:08 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-19 17:16:35 | Dunamale (Aththanagalu Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-19 17:08:40 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | -0.013 |  |
| 2026-12-19 17:06:11 | Manampitiya (Mahaweli Ganga) | 2.56 | 🟢 Normal | -0.019 |  |
| 2026-12-19 17:04:32 | Putupaula (Kalu Ganga) | 0.36 | 🟢 Normal | -0.020 |  |
| 2026-12-19 17:01:43 | Thanthirimale (Malwathu Oya) | 1.98 | 🟢 Normal | -0.020 |  |
| 2026-12-19 17:05:23 | Glencourse (Kelani Ganga) | 9.71 | 🟢 Normal | -0.032 |  |
| 2026-12-19 17:06:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | -0.048 |  |
| 2026-12-19 17:19:08 | Weraganthota (Mahaweli Ganga) | -1.08 | 🟢 Normal | -0.053 |  |
| 2026-12-19 17:00:43 | Padiyathalawa (Maduru Oya) | 1.09 | 🟢 Normal | -0.068 |  |
| 2026-12-19 17:10:55 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.095 |  |

## River Water Level Charts by Station

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)