# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_21:18:46-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,105 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 21:18:46 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:15:21 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:12:05 | Urawa (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:08:51 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:07:28 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | -0.086 |  |
| 2026-12-19 21:07:04 | Badalgama (Maha Oya) | 2.63 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:06:58 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-19 21:06:50 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:05:35 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 21:05:17 | Panadugama (Nilwala Ganga) | 3.78 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-19 21:05:12 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-19 21:05:05 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:05:02 | Putupaula (Kalu Ganga) | 0.51 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-19 21:04:38 | Glencourse (Kelani Ganga) | 9.59 | 🟢 Normal | -0.039 |  |
| 2026-12-19 21:04:38 | Baddegama (Gin Ganga) | 1.11 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-19 21:03:56 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-19 21:03:46 | Dunamale (Aththanagalu Oya) | 1.55 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-19 21:03:40 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | -0.020 |  |
| 2026-12-19 21:03:31 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:03:12 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-19 21:03:07 | Wellawaya (Kirindi Oya) | 0.97 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 21:03:06 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 21:03:02 | Magura (Kalu Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:03:01 | Hanwella (Kelani Ganga) | 1.33 | 🟢 Normal | -0.031 |  |
| 2026-12-19 21:02:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.06 | 🟢 Normal | -0.020 |  |
| 2026-12-19 21:02:45 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:02:42 | Giriulla (Maha Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-19 21:02:10 | Peradeniya (Mahaweli Ganga) | 2.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 21:02:01 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:01:04 | Nawalapitiya (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-19 21:01:04 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:00:51 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:00:29 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:00:15 | Manampitiya (Mahaweli Ganga) | 2.52 | 🟢 Normal | -0.010 |  |
| 2026-12-19 21:00:12 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | -0.045 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 21:06:58 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.092 | 🔺 Rising |
| 2026-12-19 21:05:12 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-19 21:05:02 | Putupaula (Kalu Ganga) | 0.51 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-19 21:05:17 | Panadugama (Nilwala Ganga) | 3.78 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-19 21:02:10 | Peradeniya (Mahaweli Ganga) | 2.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 21:03:07 | Wellawaya (Kirindi Oya) | 0.97 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-19 21:04:38 | Baddegama (Gin Ganga) | 1.11 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-19 21:03:46 | Dunamale (Aththanagalu Oya) | 1.55 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-19 21:05:35 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 21:03:06 | Pitabeddara (Nilwala Ganga) | 1.31 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 21:00:51 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:01:04 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:01:19 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 18:02:26 | Galgamuwa (Mee Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:03:02 | Magura (Kalu Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:08:51 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:02:29 | Ellagawa (Kalu Ganga) | 4.77 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:03:31 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:00:29 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:07:04 | Badalgama (Maha Oya) | 2.63 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:05:05 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:12:05 | Urawa (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:18:46 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:02:01 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-19 21:06:50 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-19 20:04:11 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | -0.010 |  |
| 2026-12-19 21:03:12 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-19 21:01:04 | Nawalapitiya (Mahaweli Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-19 18:01:47 | Thanthirimale (Malwathu Oya) | 1.97 | 🟢 Normal | -0.010 |  |
| 2026-12-19 21:02:42 | Giriulla (Maha Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2026-12-19 21:03:56 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-19 21:00:15 | Manampitiya (Mahaweli Ganga) | 2.52 | 🟢 Normal | -0.010 |  |
| 2026-12-19 21:03:40 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | -0.020 |  |
| 2026-12-19 21:02:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.06 | 🟢 Normal | -0.020 |  |
| 2026-12-19 21:03:01 | Hanwella (Kelani Ganga) | 1.33 | 🟢 Normal | -0.031 |  |
| 2026-12-19 21:04:38 | Glencourse (Kelani Ganga) | 9.59 | 🟢 Normal | -0.039 |  |
| 2026-12-19 21:00:12 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | -0.045 |  |
| 2026-12-19 18:00:09 | Weraganthota (Mahaweli Ganga) | -1.13 | 🟢 Normal | -0.073 |  |
| 2026-12-19 21:07:28 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | -0.086 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)