# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--22_12:12:40-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,450 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 12:12:40 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:10:11 | Baddegama (Gin Ganga) | 1.05 | 🟢 Normal | -0.020 |  |
| 2026-12-22 12:07:45 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | -0.009 |  |
| 2026-12-22 12:07:18 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:07:14 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:06:56 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:06:37 | Hanwella (Kelani Ganga) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-22 12:06:16 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:06:13 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:05:54 | Magura (Kalu Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-22 12:05:43 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:05:32 | Panadugama (Nilwala Ganga) | 3.05 | 🟢 Normal | -0.012 |  |
| 2026-12-22 12:04:44 | Rathnapura (Kalu Ganga) | 1.05 | 🟢 Normal | -0.011 |  |
| 2026-12-22 12:04:28 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:04:14 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 12:04:14 | Siyambalanduwa (Heda Oya) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-22 12:04:11 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 12:03:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.81 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-22 12:03:09 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:03:02 | Glencourse (Kelani Ganga) | 9.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:02:57 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:02:57 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | -0.010 |  |
| 2026-12-22 12:02:56 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:02:46 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-22 12:02:40 | Weraganthota (Mahaweli Ganga) | -1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-22 12:02:40 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-22 12:02:39 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | -0.275 |  |
| 2026-12-22 12:02:26 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:02:24 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:02:21 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:01:44 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:01:33 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:01:33 | Ellagawa (Kalu Ganga) | 4.54 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:01:28 | Padiyathalawa (Maduru Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:01:22 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 12:01:18 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:01:14 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:01:07 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-22 12:01:00 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:00:13 | Nakkala (Kumbukkan Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-22 11:56:28 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 12:01:07 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-22 12:02:40 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-22 12:02:46 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-22 12:03:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.81 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-22 12:01:22 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 12:04:11 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 12:04:14 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 12:02:26 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:02:21 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:01:33 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:02:57 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:02:56 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:06:13 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:12:40 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:01:33 | Ellagawa (Kalu Ganga) | 4.54 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:01:28 | Padiyathalawa (Maduru Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:03:02 | Glencourse (Kelani Ganga) | 9.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:06:56 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:03:09 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:04:28 | Thaldena (Mahaweli Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:02:24 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:05:43 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:01:18 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:01:44 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:01:14 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:07:18 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:07:14 | Thalgahagoda (Nilwala Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:06:16 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:07:45 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | -0.009 |  |
| 2026-12-22 12:06:37 | Hanwella (Kelani Ganga) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-22 12:04:14 | Siyambalanduwa (Heda Oya) | 0.77 | 🟢 Normal | -0.010 |  |
| 2026-12-22 12:05:54 | Magura (Kalu Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-22 12:02:40 | Weraganthota (Mahaweli Ganga) | -1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-22 12:00:13 | Nakkala (Kumbukkan Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-22 12:02:57 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | -0.010 |  |
| 2026-12-22 12:04:44 | Rathnapura (Kalu Ganga) | 1.05 | 🟢 Normal | -0.011 |  |
| 2026-12-22 12:05:32 | Panadugama (Nilwala Ganga) | 3.05 | 🟢 Normal | -0.012 |  |
| 2026-12-22 12:10:11 | Baddegama (Gin Ganga) | 1.05 | 🟢 Normal | -0.020 |  |
| 2026-12-22 12:02:39 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | -0.275 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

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

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)