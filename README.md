# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_16:03:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,961 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **18** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 16:03:15 | Peradeniya (Mahaweli Ganga) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-28 16:03:09 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-28 16:03:09 | Baddegama (Gin Ganga) | 1.58 | 🟢 Normal | -0.050 |  |
| 2026-12-28 16:03:05 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-12-28 16:02:52 | Kithulgala (Kelani Ganga) | 1.79 | 🟢 Normal | 0.361 | 🔺 Rising |
| 2026-12-28 16:02:28 | Putupaula (Kalu Ganga) | 1.00 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-28 16:02:22 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-28 16:02:18 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-28 16:02:16 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 16:02:15 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-28 16:02:13 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | -0.031 |  |
| 2026-12-28 16:02:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.06 | 🟢 Normal | -0.166 |  |
| 2026-12-28 16:02:04 | Moragaswewa (Deduru Oya) | 0.92 | 🟢 Normal | -0.052 |  |
| 2026-12-28 16:01:20 | Magura (Kalu Ganga) | 2.40 | 🟢 Normal | -0.053 |  |
| 2026-12-28 16:01:07 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-28 16:01:00 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 16:00:39 | Manampitiya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 16:00:19 | Weraganthota (Mahaweli Ganga) | -1.39 | 🟢 Normal | -0.043 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 16:02:52 | Kithulgala (Kelani Ganga) | 1.79 | 🟢 Normal | 0.361 | 🔺 Rising |
| 2026-12-28 15:07:30 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-28 16:02:28 | Putupaula (Kalu Ganga) | 1.00 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-28 16:02:15 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-28 15:04:59 | Thalgahagoda (Nilwala Ganga) | 0.41 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-28 16:01:00 | Thanthirimale (Malwathu Oya) | 1.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 13:02:07 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 15:03:49 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 15:04:15 | Galgamuwa (Mee Oya) | 0.22 | 🟢 Normal | 0.000 |  |
| 2026-12-28 15:03:33 | Pitabeddara (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-28 15:02:10 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-28 15:01:34 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-28 15:02:11 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-28 16:02:16 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-28 15:03:05 | Badalgama (Maha Oya) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-12-28 15:02:27 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 16:00:39 | Manampitiya (Mahaweli Ganga) | 1.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 15:04:08 | Thawalama (Gin Ganga) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 15:02:24 | Urawa (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-28 15:06:32 | Kuda Oya (Kirindi Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-28 15:08:31 | Panadugama (Nilwala Ganga) | 2.97 | 🟢 Normal | -0.010 |  |
| 2026-12-28 15:03:52 | Giriulla (Maha Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-28 16:02:18 | Nawalapitiya (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-28 16:03:15 | Peradeniya (Mahaweli Ganga) | 1.67 | 🟢 Normal | -0.010 |  |
| 2026-12-28 15:02:27 | Deraniyagala (Kelani Ganga) | 0.52 | 🟢 Normal | -0.010 |  |
| 2026-12-28 16:03:09 | Hanwella (Kelani Ganga) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-28 16:02:22 | Dunamale (Aththanagalu Oya) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-28 16:01:07 | Thanamalwila (Kirindi Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-28 16:03:05 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2026-12-28 15:00:59 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-28 15:02:29 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.020 |  |
| 2026-12-28 16:02:13 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | -0.031 |  |
| 2026-12-28 16:00:19 | Weraganthota (Mahaweli Ganga) | -1.39 | 🟢 Normal | -0.043 |  |
| 2026-12-28 15:03:21 | Rathnapura (Kalu Ganga) | 1.68 | 🟢 Normal | -0.045 |  |
| 2026-12-28 16:03:09 | Baddegama (Gin Ganga) | 1.58 | 🟢 Normal | -0.050 |  |
| 2026-12-28 16:02:04 | Moragaswewa (Deduru Oya) | 0.92 | 🟢 Normal | -0.052 |  |
| 2026-12-28 16:01:20 | Magura (Kalu Ganga) | 2.40 | 🟢 Normal | -0.053 |  |
| 2026-12-28 15:03:15 | Ellagawa (Kalu Ganga) | 5.69 | 🟢 Normal | -0.094 |  |
| 2026-12-28 16:02:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.06 | 🟢 Normal | -0.166 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)