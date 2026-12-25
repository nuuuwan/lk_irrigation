# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_05:23:41-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **351,865 measurements** from **39** stations.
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
| 2026-12-25 05:23:41 | Magura (Kalu Ganga) | 2.23 | 🟢 Normal | -0.113 |  |
| 2026-12-25 05:15:02 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:13:36 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.071 |  |
| 2026-12-25 05:11:10 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:10:14 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:08:39 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:07:30 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 05:06:51 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.257 | 🔺 Rising |
| 2026-12-25 05:06:43 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-25 05:06:10 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 540.000 | 🔺 Rising |
| 2026-12-25 05:06:09 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 540.000 | 🔺 Rising |
| 2026-12-25 05:06:01 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:05:52 | Manampitiya (Mahaweli Ganga) | 2.55 | 🟢 Normal | -0.039 |  |
| 2026-12-25 05:05:46 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | -0.021 |  |
| 2026-12-25 05:05:34 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:05:28 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:05:14 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:04:46 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-25 05:04:44 | Dunamale (Aththanagalu Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:04:36 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:04:32 | Ellagawa (Kalu Ganga) | 4.63 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 05:04:28 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:03:53 | Nakkala (Kumbukkan Oya) | 2.77 | 🟢 Normal | -0.070 |  |
| 2026-12-25 05:03:53 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:03:34 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:03:18 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-25 05:03:14 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | -0.051 |  |
| 2026-12-25 05:02:51 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 05:02:34 | Padiyathalawa (Maduru Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:02:34 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:02:26 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | -0.021 |  |
| 2026-12-25 05:02:05 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:01:56 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:01:53 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:01:41 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 05:00:13 | Siyambalanduwa (Heda Oya) | 3.78 | 🟢 Normal | -0.106 |  |
| 2026-12-25 05:00:12 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-25 04:57:02 | Magura (Kalu Ganga) | 2.28 | 🟢 Normal | -0.113 |  |
| 2026-12-25 04:56:41 | Putupaula (Kalu Ganga) | 0.57 | 🟢 Normal | -0.071 |  |
| 2026-12-25 04:54:30 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 05:06:10 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | 540.000 | 🔺 Rising |
| 2026-12-25 05:06:51 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.257 | 🔺 Rising |
| 2026-12-25 05:06:43 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-25 05:04:46 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-25 04:09:14 | Panadugama (Nilwala Ganga) | 3.72 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-25 05:03:18 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-25 05:00:12 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-24 18:02:09 | Thanthirimale (Malwathu Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-24 18:00:14 | Weraganthota (Mahaweli Ganga) | -1.27 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-25 05:07:30 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 05:01:41 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 05:02:51 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 05:04:32 | Ellagawa (Kalu Ganga) | 4.63 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-24 18:10:34 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 05:04:28 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:15:02 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:06:01 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:05:28 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:05:34 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:02:05 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:11:10 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:02:34 | Padiyathalawa (Maduru Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:04:36 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:02:34 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:04:44 | Dunamale (Aththanagalu Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:08:39 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:03:34 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:05:14 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:10:14 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:01:56 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 05:02:26 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | -0.021 |  |
| 2026-12-25 05:05:46 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | -0.021 |  |
| 2026-12-25 05:05:52 | Manampitiya (Mahaweli Ganga) | 2.55 | 🟢 Normal | -0.039 |  |
| 2026-12-25 05:03:14 | Urawa (Nilwala Ganga) | 0.90 | 🟢 Normal | -0.051 |  |
| 2026-12-25 05:03:53 | Nakkala (Kumbukkan Oya) | 2.77 | 🟢 Normal | -0.070 |  |
| 2026-12-25 05:13:36 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.071 |  |
| 2026-12-25 05:00:13 | Siyambalanduwa (Heda Oya) | 3.78 | 🟢 Normal | -0.106 |  |
| 2026-12-25 05:23:41 | Magura (Kalu Ganga) | 2.23 | 🟢 Normal | -0.113 |  |
| 2026-12-25 03:08:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.29 | 🟢 Normal | -4.390 |  |

## River Water Level Charts by Station

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)