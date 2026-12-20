# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_08:03:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,488 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 08:03:23 | Thaldena (Mahaweli Ganga) | 1.09 | 🟢 Normal | -0.011 |  |
| 2026-12-20 08:03:22 | Ellagawa (Kalu Ganga) | 4.73 | 🟢 Normal | -0.010 |  |
| 2026-12-20 08:03:22 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:02:58 | Thanthirimale (Malwathu Oya) | 1.94 | 🟢 Normal | -0.010 |  |
| 2026-12-20 08:02:45 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.038 |  |
| 2026-12-20 08:02:43 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:02:41 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:02:37 | Weraganthota (Mahaweli Ganga) | -1.02 | 🟢 Normal | 0.225 | 🔺 Rising |
| 2026-12-20 08:02:25 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:02:25 | Nagalagam Street (Kelani Ganga) | 0.32 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-20 08:02:16 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:02:14 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 08:02:08 | Panadugama (Nilwala Ganga) | 3.80 | 🟢 Normal | -0.023 |  |
| 2026-12-20 08:01:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:01:31 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:01:31 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:01:28 | Padiyathalawa (Maduru Oya) | 1.08 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-12-20 08:00:49 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:00:43 | Magura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:00:07 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:38:35 | Pitabeddara (Nilwala Ganga) | 1.29 | 🟢 Normal | -0.020 |  |
| 2026-12-20 07:28:56 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 08:02:37 | Weraganthota (Mahaweli Ganga) | -1.02 | 🟢 Normal | 0.225 | 🔺 Rising |
| 2026-12-20 07:07:33 | Kithulgala (Kelani Ganga) | 1.91 | 🟢 Normal | 0.116 | 🔺 Rising |
| 2026-12-20 08:01:28 | Padiyathalawa (Maduru Oya) | 1.08 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-12-20 07:03:31 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-20 07:14:56 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-20 08:02:25 | Nagalagam Street (Kelani Ganga) | 0.32 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-20 07:06:03 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 08:02:14 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 07:13:23 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-20 08:02:41 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:00:07 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:28:56 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:00:49 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:01:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:07:16 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:41 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:05:43 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:00:43 | Magura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:01:31 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:03:22 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:02:16 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:55 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:02:25 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:02:43 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:14:13 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-20 07:02:09 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:01:31 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:03:22 | Ellagawa (Kalu Ganga) | 4.73 | 🟢 Normal | -0.010 |  |
| 2026-12-20 07:04:43 | Katharagama (Menik Ganga) | 0.55 | 🟢 Normal | -0.010 |  |
| 2026-12-20 08:02:58 | Thanthirimale (Malwathu Oya) | 1.94 | 🟢 Normal | -0.010 |  |
| 2026-12-20 08:03:23 | Thaldena (Mahaweli Ganga) | 1.09 | 🟢 Normal | -0.011 |  |
| 2026-12-20 07:38:35 | Pitabeddara (Nilwala Ganga) | 1.29 | 🟢 Normal | -0.020 |  |
| 2026-12-20 07:03:21 | Hanwella (Kelani Ganga) | 1.38 | 🟢 Normal | -0.021 |  |
| 2026-12-20 08:02:08 | Panadugama (Nilwala Ganga) | 3.80 | 🟢 Normal | -0.023 |  |
| 2026-12-20 08:02:45 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.038 |  |
| 2026-12-20 07:08:10 | Glencourse (Kelani Ganga) | 9.61 | 🟢 Normal | -0.047 |  |
| 2026-12-20 07:03:10 | Peradeniya (Mahaweli Ganga) | 2.28 | 🟢 Normal | -0.091 |  |
| 2026-12-20 07:05:10 | Putupaula (Kalu Ganga) | 0.41 | 🟢 Normal | -0.092 |  |
| 2026-12-20 07:08:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.09 | 🟢 Normal | -0.138 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)