# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_08:17:43-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,507 measurements** from **39** stations.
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
| 2026-12-20 08:17:43 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:17:14 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:16:07 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:12:36 | Thalgahagoda (Nilwala Ganga) | 0.86 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 08:11:24 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | -0.009 |  |
| 2026-12-20 08:09:38 | Kithulgala (Kelani Ganga) | 1.31 | 🟢 Normal | -0.580 |  |
| 2026-12-20 08:09:24 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-20 08:08:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.00 | 🟢 Normal | -0.090 |  |
| 2026-12-20 08:08:32 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:06:28 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | -0.009 |  |
| 2026-12-20 08:06:19 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:06:17 | Pitabeddara (Nilwala Ganga) | 1.27 | 🟢 Normal | -0.043 |  |
| 2026-12-20 08:06:09 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:06:04 | Peradeniya (Mahaweli Ganga) | 2.23 | 🟢 Normal | -0.048 |  |
| 2026-12-20 08:05:55 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 08:05:01 | Glencourse (Kelani Ganga) | 9.59 | 🟢 Normal | -0.021 |  |
| 2026-12-20 08:04:50 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 08:04:17 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2026-12-20 08:04:08 | Hanwella (Kelani Ganga) | 1.37 | 🟢 Normal | -0.010 |  |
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

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 08:02:37 | Weraganthota (Mahaweli Ganga) | -1.02 | 🟢 Normal | 0.225 | 🔺 Rising |
| 2026-12-20 08:01:28 | Padiyathalawa (Maduru Oya) | 1.08 | 🟢 Normal | 0.104 | 🔺 Rising |
| 2026-12-20 08:09:24 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-20 08:02:25 | Nagalagam Street (Kelani Ganga) | 0.32 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-20 08:12:36 | Thalgahagoda (Nilwala Ganga) | 0.86 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 08:02:14 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 08:04:50 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 08:05:55 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 08:02:41 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:00:07 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:06:19 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:00:49 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:01:40 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:17:14 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:17:43 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:00:43 | Magura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:06:09 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:01:31 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:03:22 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:02:16 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:02:25 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:08:32 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:02:43 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:16:07 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:01:31 | Thanamalwila (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-20 08:11:24 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | -0.009 |  |
| 2026-12-20 08:06:28 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | -0.009 |  |
| 2026-12-20 08:04:08 | Hanwella (Kelani Ganga) | 1.37 | 🟢 Normal | -0.010 |  |
| 2026-12-20 08:03:22 | Ellagawa (Kalu Ganga) | 4.73 | 🟢 Normal | -0.010 |  |
| 2026-12-20 08:02:58 | Thanthirimale (Malwathu Oya) | 1.94 | 🟢 Normal | -0.010 |  |
| 2026-12-20 08:04:17 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2026-12-20 08:03:23 | Thaldena (Mahaweli Ganga) | 1.09 | 🟢 Normal | -0.011 |  |
| 2026-12-20 08:05:01 | Glencourse (Kelani Ganga) | 9.59 | 🟢 Normal | -0.021 |  |
| 2026-12-20 08:02:08 | Panadugama (Nilwala Ganga) | 3.80 | 🟢 Normal | -0.023 |  |
| 2026-12-20 08:02:45 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.038 |  |
| 2026-12-20 08:06:17 | Pitabeddara (Nilwala Ganga) | 1.27 | 🟢 Normal | -0.043 |  |
| 2026-12-20 08:06:04 | Peradeniya (Mahaweli Ganga) | 2.23 | 🟢 Normal | -0.048 |  |
| 2026-12-20 08:08:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.00 | 🟢 Normal | -0.090 |  |
| 2026-12-20 08:09:38 | Kithulgala (Kelani Ganga) | 1.31 | 🟢 Normal | -0.580 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)