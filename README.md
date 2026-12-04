# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_19:03:02-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,564 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Thalgahagoda — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **12** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 19:03:02 | Rathnapura (Kalu Ganga) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-04 19:01:58 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:01:52 | Pitabeddara (Nilwala Ganga) | 1.95 | 🟢 Normal | -0.049 |  |
| 2026-12-04 19:01:35 | Baddegama (Gin Ganga) | 2.93 | 🟢 Normal | -0.037 |  |
| 2026-12-04 19:01:33 | Yaka Wewa (Ma Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:01:21 | Horowpothana (Yan Oya) | 3.70 | 🟢 Normal | -0.030 |  |
| 2026-12-04 19:01:19 | Peradeniya (Mahaweli Ganga) | 2.47 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-04 19:01:18 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:01:18 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | -0.022 |  |
| 2026-12-04 19:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-04 19:01:05 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-04 19:00:56 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 18:02:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.08 | 🟡 Alert | -0.020 |  |
| 2026-12-04 19:01:18 | Thalgahagoda (Nilwala Ganga) | 1.53 | 🟡 Alert | -0.022 |  |
| 2026-12-04 18:01:52 | Magura (Kalu Ganga) | 4.69 | 🟡 Alert | -0.025 |  |
| 2026-12-04 19:01:19 | Peradeniya (Mahaweli Ganga) | 2.47 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-04 18:02:27 | Weraganthota (Mahaweli Ganga) | -1.82 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-04 19:01:05 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-04 18:21:00 | Panadugama (Nilwala Ganga) | 4.94 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-04 18:02:57 | Thaldena (Mahaweli Ganga) | 0.81 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-04 18:01:39 | Moragaswewa (Deduru Oya) | 2.31 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-04 18:05:57 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-04 18:05:36 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 19:00:56 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:01:33 | Yaka Wewa (Ma Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:06:39 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:01:56 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:04:37 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:01:18 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 19:01:58 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:01:02 | Thanthirimale (Malwathu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:01:26 | Kuda Oya (Kirindi Oya) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-04 18:07:35 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | -0.009 |  |
| 2026-12-04 19:03:02 | Rathnapura (Kalu Ganga) | 1.73 | 🟢 Normal | -0.010 |  |
| 2026-12-04 18:01:34 | Manampitiya (Mahaweli Ganga) | 1.87 | 🟢 Normal | -0.010 |  |
| 2026-12-04 19:01:11 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.010 |  |
| 2026-12-04 18:01:46 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-04 18:03:41 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | -0.010 |  |
| 2026-12-04 18:03:10 | Giriulla (Maha Oya) | 1.66 | 🟢 Normal | -0.019 |  |
| 2026-12-04 18:02:22 | Ellagawa (Kalu Ganga) | 5.54 | 🟢 Normal | -0.022 |  |
| 2026-12-04 18:02:17 | Thanamalwila (Kirindi Oya) | 1.37 | 🟢 Normal | -0.030 |  |
| 2026-12-04 18:07:25 | Badalgama (Maha Oya) | 2.97 | 🟢 Normal | -0.030 |  |
| 2026-12-04 19:01:21 | Horowpothana (Yan Oya) | 3.70 | 🟢 Normal | -0.030 |  |
| 2026-12-04 18:01:22 | Putupaula (Kalu Ganga) | 1.20 | 🟢 Normal | -0.033 |  |
| 2026-12-04 18:14:49 | Dunamale (Aththanagalu Oya) | 2.48 | 🟢 Normal | -0.033 |  |
| 2026-12-04 18:02:24 | Thawalama (Gin Ganga) | 2.17 | 🟢 Normal | -0.033 |  |
| 2026-12-04 19:01:35 | Baddegama (Gin Ganga) | 2.93 | 🟢 Normal | -0.037 |  |
| 2026-12-04 19:01:52 | Pitabeddara (Nilwala Ganga) | 1.95 | 🟢 Normal | -0.049 |  |
| 2026-12-04 18:03:48 | Hanwella (Kelani Ganga) | 2.22 | 🟢 Normal | -0.058 |  |
| 2026-12-04 18:13:54 | Padiyathalawa (Maduru Oya) | 1.40 | 🟢 Normal | -0.083 |  |
| 2026-12-04 18:02:34 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | -0.157 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)