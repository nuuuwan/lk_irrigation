# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_09:15:08-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,023 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **37** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 09:15:08 | Padiyathalawa (Maduru Oya) | 1.47 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-25 09:14:04 | Thalgahagoda (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.013 |  |
| 2026-12-25 09:10:11 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:09:22 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:09:00 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:08:38 | Baddegama (Gin Ganga) | 2.12 | 🟢 Normal | -0.019 |  |
| 2026-12-25 09:08:03 | Siyambalanduwa (Heda Oya) | 2.99 | 🟢 Normal | -0.580 |  |
| 2026-12-25 09:07:56 | Rathnapura (Kalu Ganga) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-25 09:07:46 | Giriulla (Maha Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:07:28 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 09:07:08 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:05:54 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.143 |  |
| 2026-12-25 09:05:43 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | -0.010 |  |
| 2026-12-25 09:04:59 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | -0.110 |  |
| 2026-12-25 09:04:56 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 09:04:51 | Glencourse (Kelani Ganga) | 9.11 | 🟢 Normal | -0.031 |  |
| 2026-12-25 09:03:55 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:03:48 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-25 09:03:26 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:03:25 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:03:20 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.020 |  |
| 2026-12-25 09:03:07 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.023 |  |
| 2026-12-25 09:02:59 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.80 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-25 09:02:54 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:02:34 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 09:02:27 | Manampitiya (Mahaweli Ganga) | 2.57 | 🟢 Normal | 0.166 | 🔺 Rising |
| 2026-12-25 09:02:17 | Weraganthota (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.794 | 🔺 Rising |
| 2026-12-25 09:01:51 | Thaldena (Mahaweli Ganga) | 1.74 | 🟢 Normal | -0.170 |  |
| 2026-12-25 09:01:37 | Panadugama (Nilwala Ganga) | 3.96 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-25 09:01:30 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:01:24 | Moraketiya (Walawe Ganga) | 1.60 | 🟢 Normal | -0.101 |  |
| 2026-12-25 09:01:23 | Ellagawa (Kalu Ganga) | 4.67 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 09:01:18 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-25 09:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:00:55 | Nakkala (Kumbukkan Oya) | 2.10 | 🟢 Normal | -0.119 |  |
| 2026-12-25 09:00:21 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 09:00:21 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 09:02:17 | Weraganthota (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.794 | 🔺 Rising |
| 2026-12-25 09:02:27 | Manampitiya (Mahaweli Ganga) | 2.57 | 🟢 Normal | 0.166 | 🔺 Rising |
| 2026-12-25 09:01:37 | Panadugama (Nilwala Ganga) | 3.96 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-25 09:15:08 | Padiyathalawa (Maduru Oya) | 1.47 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-25 09:02:59 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.80 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-25 09:01:23 | Ellagawa (Kalu Ganga) | 4.67 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 09:00:21 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 09:04:56 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 09:02:34 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 09:07:28 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 09:02:54 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:01:09 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:09:22 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:07:46 | Giriulla (Maha Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:09:00 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:03:55 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:03:25 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:07:08 | Katharagama (Menik Ganga) | 0.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:03:26 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:10:11 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:01:30 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:00:21 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 09:05:43 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | -0.010 |  |
| 2026-12-25 09:07:56 | Rathnapura (Kalu Ganga) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-25 09:01:18 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-25 09:03:48 | Hanwella (Kelani Ganga) | 0.87 | 🟢 Normal | -0.010 |  |
| 2026-12-25 09:14:04 | Thalgahagoda (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.013 |  |
| 2026-12-25 09:08:38 | Baddegama (Gin Ganga) | 2.12 | 🟢 Normal | -0.019 |  |
| 2026-12-25 09:03:20 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.020 |  |
| 2026-12-25 08:08:18 | Urawa (Nilwala Ganga) | 0.80 | 🟢 Normal | -0.023 |  |
| 2026-12-25 09:03:07 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.023 |  |
| 2026-12-25 09:04:51 | Glencourse (Kelani Ganga) | 9.11 | 🟢 Normal | -0.031 |  |
| 2026-12-25 08:22:34 | Magura (Kalu Ganga) | 2.01 | 🟢 Normal | -0.095 |  |
| 2026-12-25 09:01:24 | Moraketiya (Walawe Ganga) | 1.60 | 🟢 Normal | -0.101 |  |
| 2026-12-25 09:04:59 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | -0.110 |  |
| 2026-12-25 09:00:55 | Nakkala (Kumbukkan Oya) | 2.10 | 🟢 Normal | -0.119 |  |
| 2026-12-25 09:05:54 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.143 |  |
| 2026-12-25 09:01:51 | Thaldena (Mahaweli Ganga) | 1.74 | 🟢 Normal | -0.170 |  |
| 2026-12-25 09:08:03 | Siyambalanduwa (Heda Oya) | 2.99 | 🟢 Normal | -0.580 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)