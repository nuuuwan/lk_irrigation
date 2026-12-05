# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_09:14:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,092 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **42** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 09:14:25 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-05 09:11:29 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:10:55 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:10:03 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:09:04 | Magura (Kalu Ganga) | 3.68 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:08:58 | Galgamuwa (Mee Oya) | 0.49 | 🟢 Normal | 1.059 | 🔺 Rising |
| 2026-12-05 09:08:24 | Galgamuwa (Mee Oya) | 0.48 | 🟢 Normal | 1.059 | 🔺 Rising |
| 2026-12-05 09:08:12 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:08:01 | Moragaswewa (Deduru Oya) | 2.41 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 09:07:57 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | -0.028 |  |
| 2026-12-05 09:07:47 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:06:58 | Peradeniya (Mahaweli Ganga) | 2.39 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-05 09:06:36 | Baddegama (Gin Ganga) | 2.80 | 🟢 Normal | -0.010 |  |
| 2026-12-05 09:05:48 | Thaldena (Mahaweli Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:05:33 | Pitabeddara (Nilwala Ganga) | 1.52 | 🟢 Normal | -0.019 |  |
| 2026-12-05 09:05:17 | Badalgama (Maha Oya) | 2.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 09:05:07 | Thanamalwila (Kirindi Oya) | 1.17 | 🟢 Normal | -0.030 |  |
| 2026-12-05 09:05:01 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-05 09:04:59 | Magura (Kalu Ganga) | 3.68 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:04:17 | Weraganthota (Mahaweli Ganga) | -0.88 | 🟢 Normal | 0.143 | 🔺 Rising |
| 2026-12-05 09:04:05 | Horowpothana (Yan Oya) | 3.22 | 🟢 Normal | -0.029 |  |
| 2026-12-05 09:04:05 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:04:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.10 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-05 09:03:49 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:03:25 | Nakkala (Kumbukkan Oya) | 1.44 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-05 09:03:13 | Wellawaya (Kirindi Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:02:59 | Hanwella (Kelani Ganga) | 1.88 | 🟢 Normal | -0.041 |  |
| 2026-12-05 09:02:56 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:02:56 | Giriulla (Maha Oya) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-05 09:02:48 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 09:02:46 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:02:37 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:02:35 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:02:34 | Panadugama (Nilwala Ganga) | 4.84 | 🟢 Normal | -0.074 |  |
| 2026-12-05 09:02:29 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:02:16 | Thawalama (Gin Ganga) | 2.30 | 🟢 Normal | -0.317 |  |
| 2026-12-05 09:01:55 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:01:46 | Rathnapura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.037 |  |
| 2026-12-05 09:01:21 | Thanthirimale (Malwathu Oya) | 1.82 | 🟢 Normal | -0.011 |  |
| 2026-12-05 09:01:19 | Manampitiya (Mahaweli Ganga) | 2.20 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-05 09:00:31 | Siyambalanduwa (Heda Oya) | 1.07 | 🟢 Normal | -0.031 |  |
| 2026-12-05 09:00:24 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 09:04:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.10 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-05 09:14:25 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-05 09:08:58 | Galgamuwa (Mee Oya) | 0.49 | 🟢 Normal | 1.059 | 🔺 Rising |
| 2026-12-05 09:04:17 | Weraganthota (Mahaweli Ganga) | -0.88 | 🟢 Normal | 0.143 | 🔺 Rising |
| 2026-12-05 09:01:19 | Manampitiya (Mahaweli Ganga) | 2.20 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-05 09:06:58 | Peradeniya (Mahaweli Ganga) | 2.39 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-05 09:05:01 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-05 09:02:48 | Holombuwa (Kelani Ganga) | 0.72 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 09:03:25 | Nakkala (Kumbukkan Oya) | 1.44 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-05 09:05:17 | Badalgama (Maha Oya) | 2.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 09:08:01 | Moragaswewa (Deduru Oya) | 2.41 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-05 09:02:37 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:03:13 | Wellawaya (Kirindi Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:02:29 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:02:35 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:09:04 | Magura (Kalu Ganga) | 3.68 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:11:29 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:04:05 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:10:55 | Padiyathalawa (Maduru Oya) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:07:47 | Glencourse (Kelani Ganga) | 9.86 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:02:56 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:01:55 | Dunamale (Aththanagalu Oya) | 2.12 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:05:48 | Thaldena (Mahaweli Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:02:46 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:03:49 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:08:12 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-05 09:06:36 | Baddegama (Gin Ganga) | 2.80 | 🟢 Normal | -0.010 |  |
| 2026-12-05 09:01:21 | Thanthirimale (Malwathu Oya) | 1.82 | 🟢 Normal | -0.011 |  |
| 2026-12-05 09:00:24 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | -0.011 |  |
| 2026-12-05 09:05:33 | Pitabeddara (Nilwala Ganga) | 1.52 | 🟢 Normal | -0.019 |  |
| 2026-12-05 09:02:56 | Giriulla (Maha Oya) | 1.52 | 🟢 Normal | -0.020 |  |
| 2026-12-05 09:07:57 | Ellagawa (Kalu Ganga) | 5.55 | 🟢 Normal | -0.028 |  |
| 2026-12-05 09:04:05 | Horowpothana (Yan Oya) | 3.22 | 🟢 Normal | -0.029 |  |
| 2026-12-05 09:05:07 | Thanamalwila (Kirindi Oya) | 1.17 | 🟢 Normal | -0.030 |  |
| 2026-12-05 09:00:31 | Siyambalanduwa (Heda Oya) | 1.07 | 🟢 Normal | -0.031 |  |
| 2026-12-05 09:01:46 | Rathnapura (Kalu Ganga) | 1.70 | 🟢 Normal | -0.037 |  |
| 2026-12-05 09:02:59 | Hanwella (Kelani Ganga) | 1.88 | 🟢 Normal | -0.041 |  |
| 2026-12-05 09:02:34 | Panadugama (Nilwala Ganga) | 4.84 | 🟢 Normal | -0.074 |  |
| 2026-12-05 09:02:16 | Thawalama (Gin Ganga) | 2.30 | 🟢 Normal | -0.317 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)