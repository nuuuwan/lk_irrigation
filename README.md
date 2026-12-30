# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_15:02:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,716 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **21** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 15:02:59 | Hanwella (Kelani Ganga) | 1.69 | 🟢 Normal | -0.089 |  |
| 2026-12-30 15:02:50 | Baddegama (Gin Ganga) | 1.39 | 🟢 Normal | -0.032 |  |
| 2026-12-30 15:02:47 | Nakkala (Kumbukkan Oya) | 1.92 | 🟢 Normal | -0.038 |  |
| 2026-12-30 15:02:45 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:02:45 | Galgamuwa (Mee Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:02:32 | Manampitiya (Mahaweli Ganga) | 3.58 | 🟡 Alert | -0.020 |  |
| 2026-12-30 15:02:32 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | -0.070 |  |
| 2026-12-30 15:02:30 | Siyambalanduwa (Heda Oya) | 2.03 | 🟢 Normal | -0.050 |  |
| 2026-12-30 15:02:19 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-30 15:02:17 | Kuda Oya (Kirindi Oya) | 1.91 | 🟢 Normal | -0.040 |  |
| 2026-12-30 15:02:13 | Katharagama (Menik Ganga) | 0.90 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-30 15:01:49 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-30 15:01:45 | Thanthirimale (Malwathu Oya) | 1.53 | 🟢 Normal | -0.074 |  |
| 2026-12-30 15:01:39 | Moraketiya (Walawe Ganga) | 3.75 | 🟡 Alert | 0.000 |  |
| 2026-12-30 15:01:38 | Weraganthota (Mahaweli Ganga) | -0.10 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 15:01:29 | Horowpothana (Yan Oya) | 3.07 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 15:01:15 | Wellawaya (Kirindi Oya) | 1.55 | 🟢 Normal | -0.050 |  |
| 2026-12-30 15:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-30 15:01:08 | Thanamalwila (Kirindi Oya) | 2.10 | 🟢 Normal | -0.060 |  |
| 2026-12-30 15:00:51 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-30 14:45:26 | Thanthirimale (Malwathu Oya) | 1.55 | 🟢 Normal | -0.074 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 15:01:39 | Moraketiya (Walawe Ganga) | 3.75 | 🟡 Alert | 0.000 |  |
| 2026-12-30 15:02:32 | Manampitiya (Mahaweli Ganga) | 3.58 | 🟡 Alert | -0.020 |  |
| 2026-12-30 14:11:29 | Norwood (Kelani Ganga) | 1.10 | 🟢 Normal | 0.260 | 🔺 Rising |
| 2026-12-30 14:05:56 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.233 | 🔺 Rising |
| 2026-12-30 15:02:13 | Katharagama (Menik Ganga) | 0.90 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-30 15:02:19 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-30 15:01:49 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-30 14:02:10 | Ellagawa (Kalu Ganga) | 5.28 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-30 14:09:03 | Thaldena (Mahaweli Ganga) | 1.54 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-30 15:01:29 | Horowpothana (Yan Oya) | 3.07 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-30 15:01:38 | Weraganthota (Mahaweli Ganga) | -0.10 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 14:01:35 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:00:51 | Yaka Wewa (Ma Oya) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:02:45 | Galgamuwa (Mee Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 15:02:45 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-30 14:02:54 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-30 14:10:45 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | 0.000 |  |
| 2026-12-30 14:07:54 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 14:01:14 | Thalgahagoda (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 14:06:00 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | -0.009 |  |
| 2026-12-30 14:03:58 | Thawalama (Gin Ganga) | 1.63 | 🟢 Normal | -0.011 |  |
| 2026-12-30 14:02:55 | Magura (Kalu Ganga) | 1.66 | 🟢 Normal | -0.020 |  |
| 2026-12-30 14:05:47 | Padiyathalawa (Maduru Oya) | 1.58 | 🟢 Normal | -0.020 |  |
| 2026-12-30 15:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-30 15:02:50 | Baddegama (Gin Ganga) | 1.39 | 🟢 Normal | -0.032 |  |
| 2026-12-30 15:02:47 | Nakkala (Kumbukkan Oya) | 1.92 | 🟢 Normal | -0.038 |  |
| 2026-12-30 15:02:17 | Kuda Oya (Kirindi Oya) | 1.91 | 🟢 Normal | -0.040 |  |
| 2026-12-30 14:01:52 | Dunamale (Aththanagalu Oya) | 1.34 | 🟢 Normal | -0.050 |  |
| 2026-12-30 15:02:30 | Siyambalanduwa (Heda Oya) | 2.03 | 🟢 Normal | -0.050 |  |
| 2026-12-30 15:01:15 | Wellawaya (Kirindi Oya) | 1.55 | 🟢 Normal | -0.050 |  |
| 2026-12-30 14:01:39 | Glencourse (Kelani Ganga) | 9.66 | 🟢 Normal | -0.053 |  |
| 2026-12-30 15:01:08 | Thanamalwila (Kirindi Oya) | 2.10 | 🟢 Normal | -0.060 |  |
| 2026-12-30 14:09:03 | Rathnapura (Kalu Ganga) | 2.53 | 🟢 Normal | -0.065 |  |
| 2026-12-30 14:05:13 | Peradeniya (Mahaweli Ganga) | 2.20 | 🟢 Normal | -0.070 |  |
| 2026-12-30 15:02:32 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | -0.070 |  |
| 2026-12-30 14:04:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.55 | 🟢 Normal | -0.071 |  |
| 2026-12-30 15:01:45 | Thanthirimale (Malwathu Oya) | 1.53 | 🟢 Normal | -0.074 |  |
| 2026-12-30 15:02:59 | Hanwella (Kelani Ganga) | 1.69 | 🟢 Normal | -0.089 |  |
| 2026-12-30 14:09:45 | Panadugama (Nilwala Ganga) | 3.28 | 🟢 Normal | -4.235 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)