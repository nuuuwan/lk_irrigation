# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_13:03:30-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,337 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **19** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 13:03:30 | Putupaula (Kalu Ganga) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-04 13:03:12 | Weraganthota (Mahaweli Ganga) | -2.11 | 🟢 Normal | -0.127 |  |
| 2026-12-04 13:03:10 | Hanwella (Kelani Ganga) | 2.46 | 🟢 Normal | -0.049 |  |
| 2026-12-04 13:02:44 | Nakkala (Kumbukkan Oya) | 1.34 | 🟢 Normal | -0.040 |  |
| 2026-12-04 13:02:37 | Dunamale (Aththanagalu Oya) | 2.74 | 🟢 Normal | -0.060 |  |
| 2026-12-04 13:02:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.20 | 🟡 Alert | -0.020 |  |
| 2026-12-04 13:02:33 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-04 13:02:17 | Thanamalwila (Kirindi Oya) | 1.43 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-04 13:02:15 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:02:13 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-04 13:02:08 | Yaka Wewa (Ma Oya) | 0.97 | 🟢 Normal | -0.049 |  |
| 2026-12-04 13:01:32 | Ellagawa (Kalu Ganga) | 5.62 | 🟢 Normal | -0.040 |  |
| 2026-12-04 13:01:13 | Kuda Oya (Kirindi Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:01:12 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | -0.030 |  |
| 2026-12-04 13:01:10 | Pitabeddara (Nilwala Ganga) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:00:58 | Thanthirimale (Malwathu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:00:36 | Moragaswewa (Deduru Oya) | 1.91 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-04 13:00:35 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.040 |  |
| 2026-12-04 12:28:01 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 12:28:01 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-04 13:02:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.20 | 🟡 Alert | -0.020 |  |
| 2026-12-04 12:08:52 | Magura (Kalu Ganga) | 4.97 | 🟡 Alert | -0.219 |  |
| 2026-12-04 12:07:55 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | 0.149 | 🔺 Rising |
| 2026-12-04 13:00:36 | Moragaswewa (Deduru Oya) | 1.91 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-04 13:02:33 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-04 13:02:17 | Thanamalwila (Kirindi Oya) | 1.43 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-04 12:05:20 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 13:02:15 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2026-12-04 12:09:23 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 12:04:56 | Galgamuwa (Mee Oya) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:01:10 | Pitabeddara (Nilwala Ganga) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-04 12:04:56 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-04 12:05:56 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-04 12:06:25 | Katharagama (Menik Ganga) | -0.06 | 🟢 Normal | 0.000 |  |
| 2026-12-04 12:06:10 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:00:58 | Thanthirimale (Malwathu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 11:06:25 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:01:13 | Kuda Oya (Kirindi Oya) | 1.62 | 🟢 Normal | 0.000 |  |
| 2026-12-04 13:03:30 | Putupaula (Kalu Ganga) | 1.38 | 🟢 Normal | -0.010 |  |
| 2026-12-04 12:04:48 | Glencourse (Kelani Ganga) | 10.30 | 🟢 Normal | -0.010 |  |
| 2026-12-04 13:02:13 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-04 12:08:38 | Baddegama (Gin Ganga) | 3.07 | 🟢 Normal | -0.010 |  |
| 2026-12-04 12:01:06 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-04 12:17:00 | Panadugama (Nilwala Ganga) | 4.99 | 🟢 Normal | -0.017 |  |
| 2026-12-04 12:01:17 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | -0.020 |  |
| 2026-12-04 12:05:58 | Badalgama (Maha Oya) | 3.12 | 🟢 Normal | -0.030 |  |
| 2026-12-04 13:01:12 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | -0.030 |  |
| 2026-12-04 12:02:47 | Thaldena (Mahaweli Ganga) | 0.60 | 🟢 Normal | -0.031 |  |
| 2026-12-04 13:00:35 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.040 |  |
| 2026-12-04 13:02:44 | Nakkala (Kumbukkan Oya) | 1.34 | 🟢 Normal | -0.040 |  |
| 2026-12-04 13:01:32 | Ellagawa (Kalu Ganga) | 5.62 | 🟢 Normal | -0.040 |  |
| 2026-12-04 12:04:01 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | -0.044 |  |
| 2026-12-04 13:02:08 | Yaka Wewa (Ma Oya) | 0.97 | 🟢 Normal | -0.049 |  |
| 2026-12-04 13:03:10 | Hanwella (Kelani Ganga) | 2.46 | 🟢 Normal | -0.049 |  |
| 2026-12-04 12:03:50 | Rathnapura (Kalu Ganga) | 1.83 | 🟢 Normal | -0.051 |  |
| 2026-12-04 12:04:46 | Manampitiya (Mahaweli Ganga) | 2.15 | 🟢 Normal | -0.052 |  |
| 2026-12-04 13:02:37 | Dunamale (Aththanagalu Oya) | 2.74 | 🟢 Normal | -0.060 |  |
| 2026-12-04 13:03:12 | Weraganthota (Mahaweli Ganga) | -2.11 | 🟢 Normal | -0.127 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)