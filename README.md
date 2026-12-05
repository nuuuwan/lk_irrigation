# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_00:25:05-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,665 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 00:25:05 | Magura (Kalu Ganga) | 2.29 | 🟢 Normal | -0.022 |  |
| 2026-12-06 00:24:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.68 | 🟢 Normal | -0.030 |  |
| 2026-12-06 00:23:42 | Ellagawa (Kalu Ganga) | 5.07 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-06 00:09:33 | Hanwella (Kelani Ganga) | 1.72 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-06 00:09:13 | Baddegama (Gin Ganga) | 2.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 00:07:39 | Thawalama (Gin Ganga) | 2.36 | 🟢 Normal | 38.625 | 🔺 Rising |
| 2026-12-06 00:07:36 | Putupaula (Kalu Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-06 00:07:12 | Padiyathalawa (Maduru Oya) | 3.60 | 🟢 Normal | -0.186 |  |
| 2026-12-06 00:07:06 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:06:46 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:06:03 | Thawalama (Gin Ganga) | 1.33 | 🟢 Normal | 38.625 | 🔺 Rising |
| 2026-12-06 00:05:58 | Moragaswewa (Deduru Oya) | 3.65 | 🟢 Normal | 0.370 | 🔺 Rising |
| 2026-12-06 00:05:57 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | -0.005 |  |
| 2026-12-06 00:05:57 | Kithulgala (Kelani Ganga) | 1.77 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-06 00:05:44 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:05:27 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | -0.019 |  |
| 2026-12-06 00:04:56 | Peradeniya (Mahaweli Ganga) | 3.11 | 🟢 Normal | -0.115 |  |
| 2026-12-06 00:04:32 | Rathnapura (Kalu Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:03:40 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:03:36 | Manampitiya (Mahaweli Ganga) | 3.35 | 🟡 Alert | 0.050 | 🔺 Rising |
| 2026-12-06 00:03:28 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-06 00:03:15 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:03:08 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:03:08 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.102 |  |
| 2026-12-06 00:03:04 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:03:00 | Panadugama (Nilwala Ganga) | 5.08 | 🟡 Alert | -0.040 |  |
| 2026-12-06 00:02:32 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 00:02:25 | Badalgama (Maha Oya) | 2.95 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-06 00:02:06 | Dunamale (Aththanagalu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:02:04 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:01:52 | Giriulla (Maha Oya) | 1.83 | 🟢 Normal | -0.010 |  |
| 2026-12-06 00:01:48 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:01:41 | Glencourse (Kelani Ganga) | 10.02 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-06 00:01:38 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:01:17 | Nakkala (Kumbukkan Oya) | 1.93 | 🟢 Normal | -0.040 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 00:03:36 | Manampitiya (Mahaweli Ganga) | 3.35 | 🟡 Alert | 0.050 | 🔺 Rising |
| 2026-12-06 00:05:57 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | -0.005 |  |
| 2026-12-06 00:03:00 | Panadugama (Nilwala Ganga) | 5.08 | 🟡 Alert | -0.040 |  |
| 2026-12-06 00:07:39 | Thawalama (Gin Ganga) | 2.36 | 🟢 Normal | 38.625 | 🔺 Rising |
| 2026-12-05 18:04:04 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 1.410 | 🔺 Rising |
| 2026-12-06 00:05:58 | Moragaswewa (Deduru Oya) | 3.65 | 🟢 Normal | 0.370 | 🔺 Rising |
| 2026-12-06 00:05:57 | Kithulgala (Kelani Ganga) | 1.77 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-05 23:09:32 | Horowpothana (Yan Oya) | 3.97 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-06 00:02:25 | Badalgama (Maha Oya) | 2.95 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-06 00:01:41 | Glencourse (Kelani Ganga) | 10.02 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-06 00:03:28 | Thaldena (Mahaweli Ganga) | 1.28 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-06 00:23:42 | Ellagawa (Kalu Ganga) | 5.07 | 🟢 Normal | 0.024 | 🔺 Rising |
| 2026-12-06 00:09:33 | Hanwella (Kelani Ganga) | 1.72 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-06 00:02:32 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 00:09:13 | Baddegama (Gin Ganga) | 2.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 00:05:44 | Wellawaya (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:01:38 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:09:42 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:03:40 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:07:06 | Nagalagam Street (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:03:08 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:01:48 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:02:06 | Dunamale (Aththanagalu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:03:04 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:06:46 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:04:32 | Rathnapura (Kalu Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:05:19 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:02:04 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:03:15 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:01:52 | Giriulla (Maha Oya) | 1.83 | 🟢 Normal | -0.010 |  |
| 2026-12-06 00:07:36 | Putupaula (Kalu Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-06 00:05:27 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | -0.019 |  |
| 2026-12-06 00:25:05 | Magura (Kalu Ganga) | 2.29 | 🟢 Normal | -0.022 |  |
| 2026-12-05 23:04:18 | Pitabeddara (Nilwala Ganga) | 1.92 | 🟢 Normal | -0.029 |  |
| 2026-12-06 00:24:06 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.68 | 🟢 Normal | -0.030 |  |
| 2026-12-06 00:01:17 | Nakkala (Kumbukkan Oya) | 1.93 | 🟢 Normal | -0.040 |  |
| 2026-12-06 00:03:08 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | -0.102 |  |
| 2026-12-06 00:04:56 | Peradeniya (Mahaweli Ganga) | 3.11 | 🟢 Normal | -0.115 |  |
| 2026-12-06 00:07:12 | Padiyathalawa (Maduru Oya) | 3.60 | 🟢 Normal | -0.186 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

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

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)