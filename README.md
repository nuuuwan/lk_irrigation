# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--22_18:11:30-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,686 measurements** from **39** stations.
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
| 2026-12-22 18:11:30 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-22 18:11:18 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:09:23 | Badalgama (Maha Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:09:07 | Hanwella (Kelani Ganga) | 1.07 | 🟢 Normal | -0.009 |  |
| 2026-12-22 18:06:23 | Magura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:48 | Panadugama (Nilwala Ganga) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:34 | Glencourse (Kelani Ganga) | 9.32 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:25 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:24 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:07 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:04:09 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:54 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:47 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-22 18:03:32 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 18:03:29 | Ellagawa (Kalu Ganga) | 4.53 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:12 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:07 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:00 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:02:51 | Thaldena (Mahaweli Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-22 18:02:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.74 | 🟢 Normal | -0.030 |  |
| 2026-12-22 18:02:43 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-22 18:02:41 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:02:35 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:02:03 | Putupaula (Kalu Ganga) | 0.24 | 🟢 Normal | -0.080 |  |
| 2026-12-22 18:01:38 | Padiyathalawa (Maduru Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:01:35 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:01:32 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.031 |  |
| 2026-12-22 18:01:30 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:01:26 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:01:21 | Kithulgala (Kelani Ganga) | 1.87 | 🟢 Normal | -0.053 |  |
| 2026-12-22 18:01:17 | Rathnapura (Kalu Ganga) | 1.03 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-22 18:01:16 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-22 18:00:52 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:00:23 | Pitabeddara (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-22 18:00:22 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:00:21 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:00:17 | Weraganthota (Mahaweli Ganga) | -1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-22 18:00:08 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-22 18:00:06 | Nakkala (Kumbukkan Oya) | 1.11 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 18:03:47 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-22 18:01:16 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-22 18:02:43 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-22 18:00:08 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-22 18:11:30 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-22 18:01:17 | Rathnapura (Kalu Ganga) | 1.03 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-22 18:03:32 | Deraniyagala (Kelani Ganga) | 0.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 18:00:06 | Nakkala (Kumbukkan Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:00:21 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:00:52 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:02:41 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:01:30 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:25 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:06:23 | Magura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:04:09 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:29 | Ellagawa (Kalu Ganga) | 4.53 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:01:35 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:48 | Panadugama (Nilwala Ganga) | 3.03 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:01:38 | Padiyathalawa (Maduru Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:34 | Glencourse (Kelani Ganga) | 9.32 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:24 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:00 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:11:18 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:54 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:09:23 | Badalgama (Maha Oya) | 2.44 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:05:07 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:07 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:03:12 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 17:02:55 | Urawa (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:02:35 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:01:26 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 18:09:07 | Hanwella (Kelani Ganga) | 1.07 | 🟢 Normal | -0.009 |  |
| 2026-12-22 18:02:51 | Thaldena (Mahaweli Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-22 18:00:23 | Pitabeddara (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-22 18:00:17 | Weraganthota (Mahaweli Ganga) | -1.64 | 🟢 Normal | -0.020 |  |
| 2026-12-22 18:02:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.74 | 🟢 Normal | -0.030 |  |
| 2026-12-22 18:01:32 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.031 |  |
| 2026-12-22 18:01:21 | Kithulgala (Kelani Ganga) | 1.87 | 🟢 Normal | -0.053 |  |
| 2026-12-22 18:02:03 | Putupaula (Kalu Ganga) | 0.24 | 🟢 Normal | -0.080 |  |

## River Water Level Charts by Station

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)