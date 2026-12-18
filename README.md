# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--18_16:26:06-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,030 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 16:26:06 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | -0.038 |  |
| 2026-12-18 16:17:23 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:16:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-18 16:13:49 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:12:49 | Rathnapura (Kalu Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:10:46 | Panadugama (Nilwala Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:10:11 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | -0.018 |  |
| 2026-12-18 16:09:05 | Magura (Kalu Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:08:46 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-18 16:08:39 | Dunamale (Aththanagalu Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:08:15 | Baddegama (Gin Ganga) | 1.01 | 🟢 Normal | -0.037 |  |
| 2026-12-18 16:07:11 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:06:58 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:06:34 | Glencourse (Kelani Ganga) | 9.77 | 🟢 Normal | -0.030 |  |
| 2026-12-18 16:06:22 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:06:13 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:05:38 | Peradeniya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-18 16:04:32 | Hanwella (Kelani Ganga) | 1.59 | 🟢 Normal | -0.019 |  |
| 2026-12-18 16:04:28 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:04:28 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-18 16:04:15 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:04:00 | Padiyathalawa (Maduru Oya) | 1.22 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-18 16:03:57 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:03:34 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:03:18 | Nakkala (Kumbukkan Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:03:14 | Manampitiya (Mahaweli Ganga) | 2.31 | 🟢 Normal | -0.032 |  |
| 2026-12-18 16:03:12 | Giriulla (Maha Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:03:06 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:02:51 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:02:33 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:02:22 | Thaldena (Mahaweli Ganga) | 0.69 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:02:15 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:02:03 | Weraganthota (Mahaweli Ganga) | -1.40 | 🟢 Normal | -0.031 |  |
| 2026-12-18 16:01:46 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:01:37 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:01:19 | Ellagawa (Kalu Ganga) | 4.93 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:01:15 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:01:06 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:00:17 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.033 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 16:08:46 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-18 16:04:28 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-18 16:04:00 | Padiyathalawa (Maduru Oya) | 1.22 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-18 16:00:17 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-18 16:05:38 | Peradeniya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-18 16:16:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-18 16:03:57 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:13:49 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:02:33 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:03:12 | Giriulla (Maha Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:06:13 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:09:05 | Magura (Kalu Ganga) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:06:22 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:07:11 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:02:15 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:10:46 | Panadugama (Nilwala Ganga) | 3.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:01:06 | Moraketiya (Walawe Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:01:15 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:08:39 | Dunamale (Aththanagalu Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:03:34 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:17:23 | Urawa (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:01:46 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:04:28 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-18 16:12:49 | Rathnapura (Kalu Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:04:15 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:03:18 | Nakkala (Kumbukkan Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:02:22 | Thaldena (Mahaweli Ganga) | 0.69 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:01:37 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:03:06 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:02:51 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:01:19 | Ellagawa (Kalu Ganga) | 4.93 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:06:58 | Holombuwa (Kelani Ganga) | 0.67 | 🟢 Normal | -0.010 |  |
| 2026-12-18 16:10:11 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | -0.018 |  |
| 2026-12-18 16:04:32 | Hanwella (Kelani Ganga) | 1.59 | 🟢 Normal | -0.019 |  |
| 2026-12-18 16:06:34 | Glencourse (Kelani Ganga) | 9.77 | 🟢 Normal | -0.030 |  |
| 2026-12-18 16:02:03 | Weraganthota (Mahaweli Ganga) | -1.40 | 🟢 Normal | -0.031 |  |
| 2026-12-18 16:03:14 | Manampitiya (Mahaweli Ganga) | 2.31 | 🟢 Normal | -0.032 |  |
| 2026-12-18 16:08:15 | Baddegama (Gin Ganga) | 1.01 | 🟢 Normal | -0.037 |  |
| 2026-12-18 16:26:06 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | -0.038 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)