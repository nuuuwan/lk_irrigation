# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_11:03:35-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,766 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **20** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 11:03:35 | Deraniyagala (Kelani Ganga) | 0.54 | 🟢 Normal | -0.029 |  |
| 2026-12-28 11:03:12 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 11:03:07 | Padiyathalawa (Maduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:02:58 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:02:49 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:02:48 | Giriulla (Maha Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:02:42 | Hanwella (Kelani Ganga) | 1.10 | 🟢 Normal | -0.030 |  |
| 2026-12-28 11:02:39 | Baddegama (Gin Ganga) | 1.85 | 🟢 Normal | -0.030 |  |
| 2026-12-28 11:02:24 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 11:02:22 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 11:01:47 | Pitabeddara (Nilwala Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:01:43 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-28 11:01:39 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-28 11:01:28 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:01:24 | Manampitiya (Mahaweli Ganga) | 1.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 11:01:01 | Putupaula (Kalu Ganga) | 0.99 | 🟢 Normal | -0.041 |  |
| 2026-12-28 11:00:31 | Dunamale (Aththanagalu Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:00:21 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | -0.011 |  |
| 2026-12-28 11:00:12 | Magura (Kalu Ganga) | 3.00 | 🟢 Normal | -0.181 |  |
| 2026-12-28 11:00:09 | Weraganthota (Mahaweli Ganga) | -1.22 | 🟢 Normal | -0.051 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 10:05:55 | Peradeniya (Mahaweli Ganga) | 1.86 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-28 11:01:39 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-28 11:02:22 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 11:01:24 | Manampitiya (Mahaweli Ganga) | 1.97 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 11:02:24 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 11:03:12 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 10:04:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 09:04:58 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 10:07:15 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:48 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:02:48 | Giriulla (Maha Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:09:24 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:01:47 | Pitabeddara (Nilwala Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:43 | Panadugama (Nilwala Ganga) | 2.99 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:03:07 | Padiyathalawa (Maduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:18:53 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:00:31 | Dunamale (Aththanagalu Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:02:58 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:01:28 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:08:43 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:52 | Thanthirimale (Malwathu Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:05:23 | Thawalama (Gin Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:44 | Urawa (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:08 | Kuda Oya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-28 11:02:49 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:05:00 | Badalgama (Maha Oya) | 2.28 | 🟢 Normal | -0.010 |  |
| 2026-12-28 11:01:43 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-28 11:00:21 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | -0.011 |  |
| 2026-12-28 10:02:29 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | -0.023 |  |
| 2026-12-28 11:03:35 | Deraniyagala (Kelani Ganga) | 0.54 | 🟢 Normal | -0.029 |  |
| 2026-12-28 11:02:39 | Baddegama (Gin Ganga) | 1.85 | 🟢 Normal | -0.030 |  |
| 2026-12-28 11:02:42 | Hanwella (Kelani Ganga) | 1.10 | 🟢 Normal | -0.030 |  |
| 2026-12-28 10:05:55 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.030 |  |
| 2026-12-28 11:01:01 | Putupaula (Kalu Ganga) | 0.99 | 🟢 Normal | -0.041 |  |
| 2026-12-28 11:00:09 | Weraganthota (Mahaweli Ganga) | -1.22 | 🟢 Normal | -0.051 |  |
| 2026-12-28 10:05:20 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | -0.057 |  |
| 2026-12-28 10:02:21 | Ellagawa (Kalu Ganga) | 6.09 | 🟢 Normal | -0.063 |  |
| 2026-12-28 10:02:46 | Rathnapura (Kalu Ganga) | 2.01 | 🟢 Normal | -0.102 |  |
| 2026-12-28 11:00:12 | Magura (Kalu Ganga) | 3.00 | 🟢 Normal | -0.181 |  |

## River Water Level Charts by Station

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)