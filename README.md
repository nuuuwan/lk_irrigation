# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_19:20:38-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,017 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 19:20:38 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:19:40 | Giriulla (Maha Oya) | 1.50 | 🟢 Normal | -0.008 |  |
| 2026-11-30 19:18:34 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | -0.008 |  |
| 2026-11-30 19:10:20 | Kithulgala (Kelani Ganga) | 1.98 | 🟢 Normal | 0.255 | 🔺 Rising |
| 2026-11-30 19:10:08 | Magura (Kalu Ganga) | 1.98 | 🟢 Normal | 0.134 | 🔺 Rising |
| 2026-11-30 19:09:11 | Nakkala (Kumbukkan Oya) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:08:41 | Rathnapura (Kalu Ganga) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:07:51 | Panadugama (Nilwala Ganga) | 5.33 | 🟡 Alert | -0.091 |  |
| 2026-11-30 19:07:23 | Baddegama (Gin Ganga) | 1.88 | 🟢 Normal | -0.021 |  |
| 2026-11-30 19:07:13 | Pitabeddara (Nilwala Ganga) | 1.51 | 🟢 Normal | -0.027 |  |
| 2026-11-30 19:07:05 | Thawalama (Gin Ganga) | 2.35 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-11-30 19:06:40 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:06:35 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:06:24 | Peradeniya (Mahaweli Ganga) | 2.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 19:05:45 | Hanwella (Kelani Ganga) | 1.74 | 🟢 Normal | -0.038 |  |
| 2026-11-30 19:05:23 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:05:23 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:05:21 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:05:20 | Glencourse (Kelani Ganga) | 9.73 | 🟢 Normal | -0.049 |  |
| 2026-11-30 19:04:23 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.036 |  |
| 2026-11-30 19:04:21 | Manampitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-11-30 19:02:49 | Dunamale (Aththanagalu Oya) | 2.22 | 🟢 Normal | -0.032 |  |
| 2026-11-30 19:02:48 | Badalgama (Maha Oya) | 2.80 | 🟢 Normal | -0.010 |  |
| 2026-11-30 19:02:42 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-30 19:02:31 | Deraniyagala (Kelani Ganga) | 0.69 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-11-30 19:02:29 | Ellagawa (Kalu Ganga) | 5.82 | 🟢 Normal | 2401.714 | 🔺 Rising |
| 2026-11-30 19:02:22 | Ellagawa (Kalu Ganga) | 1.15 | 🟢 Normal | 2401.714 | 🔺 Rising |
| 2026-11-30 19:01:57 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:01:34 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:01:15 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | -0.021 |  |
| 2026-11-30 19:01:08 | Nawalapitiya (Mahaweli Ganga) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-11-30 19:01:08 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:01:07 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-30 19:00:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.56 | 🟢 Normal | -0.031 |  |
| 2026-11-30 19:00:19 | Horowpothana (Yan Oya) | 1.96 | 🟢 Normal | -0.021 |  |
| 2026-11-30 19:00:19 | Nakkala (Kumbukkan Oya) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:59:30 | Padiyathalawa (Maduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 18:03:34 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 19:07:51 | Panadugama (Nilwala Ganga) | 5.33 | 🟡 Alert | -0.091 |  |
| 2026-11-30 19:02:29 | Ellagawa (Kalu Ganga) | 5.82 | 🟢 Normal | 2401.714 | 🔺 Rising |
| 2026-11-30 19:10:20 | Kithulgala (Kelani Ganga) | 1.98 | 🟢 Normal | 0.255 | 🔺 Rising |
| 2026-11-30 18:00:20 | Weraganthota (Mahaweli Ganga) | -2.35 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-11-30 19:10:08 | Magura (Kalu Ganga) | 1.98 | 🟢 Normal | 0.134 | 🔺 Rising |
| 2026-11-30 19:07:05 | Thawalama (Gin Ganga) | 2.35 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2026-11-30 19:02:31 | Deraniyagala (Kelani Ganga) | 0.69 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-11-30 19:02:42 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-30 19:04:21 | Manampitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-11-30 19:01:07 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-30 18:01:38 | Putupaula (Kalu Ganga) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 19:06:24 | Peradeniya (Mahaweli Ganga) | 2.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 19:01:34 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:09:11 | Nakkala (Kumbukkan Oya) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:20:38 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:05:23 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:06:15 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:06:40 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:59:30 | Padiyathalawa (Maduru Oya) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:01:08 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:06:35 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:05:21 | Holombuwa (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:08:41 | Rathnapura (Kalu Ganga) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:05:23 | Kuda Oya (Kirindi Oya) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-11-30 19:18:34 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | -0.008 |  |
| 2026-11-30 19:19:40 | Giriulla (Maha Oya) | 1.50 | 🟢 Normal | -0.008 |  |
| 2026-11-30 19:02:48 | Badalgama (Maha Oya) | 2.80 | 🟢 Normal | -0.010 |  |
| 2026-11-30 19:01:08 | Nawalapitiya (Mahaweli Ganga) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:00:44 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-11-30 19:00:19 | Horowpothana (Yan Oya) | 1.96 | 🟢 Normal | -0.021 |  |
| 2026-11-30 19:01:15 | Thanamalwila (Kirindi Oya) | 1.38 | 🟢 Normal | -0.021 |  |
| 2026-11-30 19:07:23 | Baddegama (Gin Ganga) | 1.88 | 🟢 Normal | -0.021 |  |
| 2026-11-30 19:07:13 | Pitabeddara (Nilwala Ganga) | 1.51 | 🟢 Normal | -0.027 |  |
| 2026-11-30 19:00:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.56 | 🟢 Normal | -0.031 |  |
| 2026-11-30 19:02:49 | Dunamale (Aththanagalu Oya) | 2.22 | 🟢 Normal | -0.032 |  |
| 2026-11-30 19:04:23 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.036 |  |
| 2026-11-30 19:05:45 | Hanwella (Kelani Ganga) | 1.74 | 🟢 Normal | -0.038 |  |
| 2026-11-30 19:05:20 | Glencourse (Kelani Ganga) | 9.73 | 🟢 Normal | -0.049 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)