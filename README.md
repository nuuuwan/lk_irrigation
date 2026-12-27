# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_16:24:47-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,091 measurements** from **39** stations.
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
| 2026-12-27 16:24:47 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:14:48 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-27 16:13:44 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-27 16:12:54 | Horowpothana (Yan Oya) | 2.12 | 🟢 Normal | -0.010 |  |
| 2026-12-27 16:12:49 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:12:01 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.034 |  |
| 2026-12-27 16:10:45 | Peradeniya (Mahaweli Ganga) | 1.89 | 🟢 Normal | -0.064 |  |
| 2026-12-27 16:10:19 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | -0.026 |  |
| 2026-12-27 16:09:02 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:08:18 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-27 16:08:06 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-27 16:07:34 | Panadugama (Nilwala Ganga) | 3.37 | 🟢 Normal | -0.028 |  |
| 2026-12-27 16:07:06 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-27 16:06:55 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:06:51 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:06:09 | Holombuwa (Kelani Ganga) | 0.47 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:06:01 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:05:43 | Katharagama (Menik Ganga) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:05:19 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | -0.095 |  |
| 2026-12-27 16:04:46 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:04:41 | Galgamuwa (Mee Oya) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:04:25 | Giriulla (Maha Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-27 16:04:06 | Glencourse (Kelani Ganga) | 9.08 | 🟢 Normal | -0.020 |  |
| 2026-12-27 16:03:53 | Manampitiya (Mahaweli Ganga) | 2.59 | 🟢 Normal | -0.106 |  |
| 2026-12-27 16:03:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.58 | 🟢 Normal | -0.118 |  |
| 2026-12-27 16:03:12 | Hanwella (Kelani Ganga) | 0.81 | 🟢 Normal | -0.010 |  |
| 2026-12-27 16:02:48 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:02:47 | Baddegama (Gin Ganga) | 1.44 | 🟢 Normal | -0.042 |  |
| 2026-12-27 16:02:35 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:02:18 | Thaldena (Mahaweli Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-27 16:02:17 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:01:57 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | -0.020 |  |
| 2026-12-27 16:01:53 | Nakkala (Kumbukkan Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-27 16:01:50 | Dunamale (Aththanagalu Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:01:45 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-27 16:01:39 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:01:18 | Siyambalanduwa (Heda Oya) | 1.27 | 🟢 Normal | -0.020 |  |
| 2026-12-27 16:01:12 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 1.031 | 🔺 Rising |
| 2026-12-27 16:00:52 | Thanthirimale (Malwathu Oya) | 1.30 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 16:01:12 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 1.031 | 🔺 Rising |
| 2026-12-27 16:07:06 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-27 16:13:44 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-27 16:14:48 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-27 16:08:18 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-27 16:00:52 | Thanthirimale (Malwathu Oya) | 1.30 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 16:08:06 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-27 16:02:35 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:04:46 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:12:49 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:04:41 | Galgamuwa (Mee Oya) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:02:48 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:01:39 | Padiyathalawa (Maduru Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:01:50 | Dunamale (Aththanagalu Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:05:43 | Katharagama (Menik Ganga) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:06:51 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:06:09 | Holombuwa (Kelani Ganga) | 0.47 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:24:47 | Rathnapura (Kalu Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:06:01 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:06:55 | Urawa (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:02:17 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:09:02 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 16:04:25 | Giriulla (Maha Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-27 16:02:18 | Thaldena (Mahaweli Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-27 16:01:45 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-27 16:01:53 | Nakkala (Kumbukkan Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-27 16:03:12 | Hanwella (Kelani Ganga) | 0.81 | 🟢 Normal | -0.010 |  |
| 2026-12-27 16:12:54 | Horowpothana (Yan Oya) | 2.12 | 🟢 Normal | -0.010 |  |
| 2026-12-27 16:01:57 | Weraganthota (Mahaweli Ganga) | -1.18 | 🟢 Normal | -0.020 |  |
| 2026-12-27 16:04:06 | Glencourse (Kelani Ganga) | 9.08 | 🟢 Normal | -0.020 |  |
| 2026-12-27 16:01:18 | Siyambalanduwa (Heda Oya) | 1.27 | 🟢 Normal | -0.020 |  |
| 2026-12-27 16:10:19 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | -0.026 |  |
| 2026-12-27 16:07:34 | Panadugama (Nilwala Ganga) | 3.37 | 🟢 Normal | -0.028 |  |
| 2026-12-27 16:12:01 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.034 |  |
| 2026-12-27 16:02:47 | Baddegama (Gin Ganga) | 1.44 | 🟢 Normal | -0.042 |  |
| 2026-12-27 16:10:45 | Peradeniya (Mahaweli Ganga) | 1.89 | 🟢 Normal | -0.064 |  |
| 2026-12-27 16:05:19 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | -0.095 |  |
| 2026-12-27 16:03:53 | Manampitiya (Mahaweli Ganga) | 2.59 | 🟢 Normal | -0.106 |  |
| 2026-12-27 16:03:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.58 | 🟢 Normal | -0.118 |  |

## River Water Level Charts by Station

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)