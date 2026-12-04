# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_17:03:04-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,495 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 17:03:04 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-04 17:02:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.10 | 🟡 Alert | -0.030 |  |
| 2026-12-04 17:02:40 | Dunamale (Aththanagalu Oya) | 2.52 | 🟢 Normal | -0.040 |  |
| 2026-12-04 17:02:33 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | -0.032 |  |
| 2026-12-04 17:02:14 | Hanwella (Kelani Ganga) | 2.28 | 🟢 Normal | -0.051 |  |
| 2026-12-04 17:02:08 | Moragaswewa (Deduru Oya) | 2.28 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-04 17:01:52 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 17:01:52 | Yaka Wewa (Ma Oya) | 0.86 | 🟢 Normal | -0.020 |  |
| 2026-12-04 17:01:43 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | -0.010 |  |
| 2026-12-04 17:01:40 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | -0.020 |  |
| 2026-12-04 17:01:38 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.158 | 🔺 Rising |
| 2026-12-04 17:01:37 | Manampitiya (Mahaweli Ganga) | 1.88 | 🟢 Normal | -0.042 |  |
| 2026-12-04 17:01:29 | Pitabeddara (Nilwala Ganga) | 2.00 | 🟢 Normal | 0.246 | 🔺 Rising |
| 2026-12-04 17:01:26 | Kuda Oya (Kirindi Oya) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-04 17:01:22 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-04 17:01:19 | Giriulla (Maha Oya) | 1.68 | 🟢 Normal | -0.021 |  |
| 2026-12-04 17:01:09 | Horowpothana (Yan Oya) | 3.75 | 🟢 Normal | -0.010 |  |
| 2026-12-04 17:01:05 | Weraganthota (Mahaweli Ganga) | -1.90 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-04 17:00:54 | Siyambalanduwa (Heda Oya) | 0.92 | 🟢 Normal | -0.031 |  |
| 2026-12-04 17:00:46 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-12-04 17:00:40 | Panadugama (Nilwala Ganga) | 4.88 | 🟢 Normal | -0.036 |  |
| 2026-12-04 16:32:28 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 16:32:28 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-04 17:02:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.10 | 🟡 Alert | -0.030 |  |
| 2026-12-04 16:07:24 | Magura (Kalu Ganga) | 4.75 | 🟡 Alert | -0.087 |  |
| 2026-12-04 17:01:29 | Pitabeddara (Nilwala Ganga) | 2.00 | 🟢 Normal | 0.246 | 🔺 Rising |
| 2026-12-04 17:01:05 | Weraganthota (Mahaweli Ganga) | -1.90 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-04 17:01:38 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.158 | 🔺 Rising |
| 2026-12-04 17:02:08 | Moragaswewa (Deduru Oya) | 2.28 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-04 16:06:43 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-04 16:10:39 | Thawalama (Gin Ganga) | 2.29 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-04 16:04:05 | Rathnapura (Kalu Ganga) | 1.73 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 16:07:20 | Peradeniya (Mahaweli Ganga) | 2.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 16:11:36 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 17:03:04 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:17:45 | Baddegama (Gin Ganga) | 3.00 | 🟢 Normal | 0.000 |  |
| 2026-12-04 17:01:52 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:06:20 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.000 |  |
| 2026-12-04 17:01:26 | Kuda Oya (Kirindi Oya) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:10:57 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.009 |  |
| 2026-12-04 17:01:43 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | -0.010 |  |
| 2026-12-04 16:04:15 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-04 17:01:22 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-04 17:01:09 | Horowpothana (Yan Oya) | 3.75 | 🟢 Normal | -0.010 |  |
| 2026-12-04 16:05:34 | Holombuwa (Kelani Ganga) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-04 16:04:22 | Ellagawa (Kalu Ganga) | 5.53 | 🟢 Normal | -0.011 |  |
| 2026-12-04 17:01:40 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | -0.020 |  |
| 2026-12-04 17:01:52 | Yaka Wewa (Ma Oya) | 0.86 | 🟢 Normal | -0.020 |  |
| 2026-12-04 17:00:46 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | -0.020 |  |
| 2026-12-04 16:01:51 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | -0.020 |  |
| 2026-12-04 17:01:19 | Giriulla (Maha Oya) | 1.68 | 🟢 Normal | -0.021 |  |
| 2026-12-04 16:04:43 | Badalgama (Maha Oya) | 3.02 | 🟢 Normal | -0.030 |  |
| 2026-12-04 16:06:45 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.031 |  |
| 2026-12-04 17:00:54 | Siyambalanduwa (Heda Oya) | 0.92 | 🟢 Normal | -0.031 |  |
| 2026-12-04 17:02:33 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | -0.032 |  |
| 2026-12-04 17:00:40 | Panadugama (Nilwala Ganga) | 4.88 | 🟢 Normal | -0.036 |  |
| 2026-12-04 16:04:50 | Putupaula (Kalu Ganga) | 1.26 | 🟢 Normal | -0.039 |  |
| 2026-12-04 17:02:40 | Dunamale (Aththanagalu Oya) | 2.52 | 🟢 Normal | -0.040 |  |
| 2026-12-04 17:01:37 | Manampitiya (Mahaweli Ganga) | 1.88 | 🟢 Normal | -0.042 |  |
| 2026-12-04 17:02:14 | Hanwella (Kelani Ganga) | 2.28 | 🟢 Normal | -0.051 |  |
| 2026-12-04 16:01:30 | Glencourse (Kelani Ganga) | 10.13 | 🟢 Normal | -0.138 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)