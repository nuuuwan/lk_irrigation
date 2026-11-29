# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--29_20:17:04-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,161 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Urawa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 20:17:04 | Baddegama (Gin Ganga) | 2.39 | 🟢 Normal | -0.033 |  |
| 2026-11-29 20:14:59 | Magura (Kalu Ganga) | 2.89 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-11-29 20:09:48 | Moragaswewa (Deduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:09:02 | Giriulla (Maha Oya) | 1.71 | 🟢 Normal | -0.018 |  |
| 2026-11-29 20:07:55 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-11-29 20:07:52 | Panadugama (Nilwala Ganga) | 5.95 | 🟡 Alert | 0.351 | 🔺 Rising |
| 2026-11-29 20:07:39 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.030 |  |
| 2026-11-29 20:06:33 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:06:17 | Thaldena (Mahaweli Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:05:59 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:05:40 | Badalgama (Maha Oya) | 3.03 | 🟢 Normal | -0.010 |  |
| 2026-11-29 20:05:18 | Deraniyagala (Kelani Ganga) | 0.68 | 🟢 Normal | -0.068 |  |
| 2026-11-29 20:05:09 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.190 |  |
| 2026-11-29 20:05:06 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:04:57 | Katharagama (Menik Ganga) | 0.55 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-11-29 20:03:45 | Padiyathalawa (Maduru Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:03:28 | Nakkala (Kumbukkan Oya) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-11-29 20:03:26 | Urawa (Nilwala Ganga) | 3.02 | 🟡 Alert | -0.070 |  |
| 2026-11-29 20:03:04 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 20:03:04 | Rathnapura (Kalu Ganga) | 2.55 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-11-29 20:03:00 | Glencourse (Kelani Ganga) | 10.09 | 🟢 Normal | -0.021 |  |
| 2026-11-29 20:02:51 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:02:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.56 | 🟢 Normal | -0.062 |  |
| 2026-11-29 20:02:35 | Dunamale (Aththanagalu Oya) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:02:12 | Kuda Oya (Kirindi Oya) | 1.92 | 🟢 Normal | -0.010 |  |
| 2026-11-29 20:02:12 | Putupaula (Kalu Ganga) | 1.48 | 🟢 Normal | -0.021 |  |
| 2026-11-29 20:02:09 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:02:08 | Hanwella (Kelani Ganga) | 2.24 | 🟢 Normal | -0.061 |  |
| 2026-11-29 20:02:06 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:02:05 | Thanamalwila (Kirindi Oya) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-11-29 20:02:02 | Pitabeddara (Nilwala Ganga) | 3.88 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-11-29 20:01:59 | Thawalama (Gin Ganga) | 2.07 | 🟢 Normal | -0.031 |  |
| 2026-11-29 20:01:35 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:01:25 | Ellagawa (Kalu Ganga) | 6.53 | 🟢 Normal | -0.070 |  |
| 2026-11-29 20:00:58 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:00:39 | Manampitiya (Mahaweli Ganga) | 1.52 | 🟢 Normal | -0.040 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-29 20:07:52 | Panadugama (Nilwala Ganga) | 5.95 | 🟡 Alert | 0.351 | 🔺 Rising |
| 2026-11-29 20:03:26 | Urawa (Nilwala Ganga) | 3.02 | 🟡 Alert | -0.070 |  |
| 2026-11-29 20:14:59 | Magura (Kalu Ganga) | 2.89 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-11-29 20:03:04 | Rathnapura (Kalu Ganga) | 2.55 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-11-29 20:04:57 | Katharagama (Menik Ganga) | 0.55 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-11-29 20:02:02 | Pitabeddara (Nilwala Ganga) | 3.88 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-11-29 20:03:04 | Wellawaya (Kirindi Oya) | 1.32 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-29 20:09:48 | Moragaswewa (Deduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:02:06 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:05:59 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:02:09 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:03:45 | Padiyathalawa (Maduru Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:01:35 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:02:51 | Siyambalanduwa (Heda Oya) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:02:35 | Dunamale (Aththanagalu Oya) | 2.70 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:06:17 | Thaldena (Mahaweli Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:05:06 | Holombuwa (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:06:33 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:00:58 | Thalgahagoda (Nilwala Ganga) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-11-29 20:07:55 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-11-29 20:03:28 | Nakkala (Kumbukkan Oya) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-11-29 20:02:12 | Kuda Oya (Kirindi Oya) | 1.92 | 🟢 Normal | -0.010 |  |
| 2026-11-29 20:02:05 | Thanamalwila (Kirindi Oya) | 1.57 | 🟢 Normal | -0.010 |  |
| 2026-11-29 20:05:40 | Badalgama (Maha Oya) | 3.03 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:00:42 | Thanthirimale (Malwathu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:03:03 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.011 |  |
| 2026-11-29 20:09:02 | Giriulla (Maha Oya) | 1.71 | 🟢 Normal | -0.018 |  |
| 2026-11-29 20:03:00 | Glencourse (Kelani Ganga) | 10.09 | 🟢 Normal | -0.021 |  |
| 2026-11-29 20:02:12 | Putupaula (Kalu Ganga) | 1.48 | 🟢 Normal | -0.021 |  |
| 2026-11-29 20:07:39 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.030 |  |
| 2026-11-29 20:01:59 | Thawalama (Gin Ganga) | 2.07 | 🟢 Normal | -0.031 |  |
| 2026-11-29 20:17:04 | Baddegama (Gin Ganga) | 2.39 | 🟢 Normal | -0.033 |  |
| 2026-11-29 20:00:39 | Manampitiya (Mahaweli Ganga) | 1.52 | 🟢 Normal | -0.040 |  |
| 2026-11-29 20:02:08 | Hanwella (Kelani Ganga) | 2.24 | 🟢 Normal | -0.061 |  |
| 2026-11-29 20:02:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.56 | 🟢 Normal | -0.062 |  |
| 2026-11-29 20:05:18 | Deraniyagala (Kelani Ganga) | 0.68 | 🟢 Normal | -0.068 |  |
| 2026-11-29 20:01:25 | Ellagawa (Kalu Ganga) | 6.53 | 🟢 Normal | -0.070 |  |
| 2026-11-29 18:00:42 | Weraganthota (Mahaweli Ganga) | -2.86 | 🟢 Normal | -0.090 |  |
| 2026-11-29 20:05:09 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.190 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)