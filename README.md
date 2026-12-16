# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_10:03:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,976 measurements** from **39** stations.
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
| 2026-12-16 10:03:07 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | -0.010 |  |
| 2026-12-16 10:02:59 | Glencourse (Kelani Ganga) | 10.58 | 🟢 Normal | -0.061 |  |
| 2026-12-16 10:02:54 | Ellagawa (Kalu Ganga) | 6.52 | 🟢 Normal | -0.061 |  |
| 2026-12-16 10:02:41 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.070 |  |
| 2026-12-16 10:02:27 | Hanwella (Kelani Ganga) | 2.79 | 🟢 Normal | -0.061 |  |
| 2026-12-16 10:02:24 | Panadugama (Nilwala Ganga) | 4.37 | 🟢 Normal | -0.041 |  |
| 2026-12-16 10:02:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.00 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-16 10:02:15 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-16 10:02:15 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:02:13 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-16 10:02:11 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-16 10:01:44 | Thanthirimale (Malwathu Oya) | 2.30 | 🟢 Normal | -0.020 |  |
| 2026-12-16 10:01:43 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:01:31 | Manampitiya (Mahaweli Ganga) | 2.95 | 🟢 Normal | -0.010 |  |
| 2026-12-16 10:01:28 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:01:18 | Thaldena (Mahaweli Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:01:05 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:00:49 | Moragaswewa (Deduru Oya) | 2.51 | 🟢 Normal | -0.054 |  |
| 2026-12-16 10:00:41 | Weraganthota (Mahaweli Ganga) | -1.02 | 🟢 Normal | -0.021 |  |
| 2026-12-16 10:00:18 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 10:02:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.00 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-16 10:01:43 | Wellawaya (Kirindi Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:00:18 | Nakkala (Kumbukkan Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:01:28 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:02:15 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:03:09 | Galgamuwa (Mee Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:04:27 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:01:05 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:01:18 | Thaldena (Mahaweli Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:04:35 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:06:44 | Peradeniya (Mahaweli Ganga) | 3.30 | 🟢 Normal | 0.000 |  |
| 2026-12-16 09:08:35 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-16 10:02:11 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | -0.010 |  |
| 2026-12-16 10:03:07 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | -0.010 |  |
| 2026-12-16 10:01:31 | Manampitiya (Mahaweli Ganga) | 2.95 | 🟢 Normal | -0.010 |  |
| 2026-12-16 10:02:13 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-16 10:02:15 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-16 09:01:03 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.011 |  |
| 2026-12-16 09:00:06 | Horowpothana (Yan Oya) | 2.37 | 🟢 Normal | -0.011 |  |
| 2026-12-16 09:04:17 | Baddegama (Gin Ganga) | 2.24 | 🟢 Normal | -0.011 |  |
| 2026-12-16 09:05:31 | Deraniyagala (Kelani Ganga) | 0.84 | 🟢 Normal | -0.019 |  |
| 2026-12-16 10:01:44 | Thanthirimale (Malwathu Oya) | 2.30 | 🟢 Normal | -0.020 |  |
| 2026-12-16 10:00:41 | Weraganthota (Mahaweli Ganga) | -1.02 | 🟢 Normal | -0.021 |  |
| 2026-12-16 09:04:58 | Badalgama (Maha Oya) | 3.17 | 🟢 Normal | -0.031 |  |
| 2026-12-16 10:02:24 | Panadugama (Nilwala Ganga) | 4.37 | 🟢 Normal | -0.041 |  |
| 2026-12-16 09:02:59 | Dunamale (Aththanagalu Oya) | 2.44 | 🟢 Normal | -0.041 |  |
| 2026-12-16 09:04:37 | Putupaula (Kalu Ganga) | 1.43 | 🟢 Normal | -0.044 |  |
| 2026-12-16 09:08:31 | Thalgahagoda (Nilwala Ganga) | 1.10 | 🟢 Normal | -0.045 |  |
| 2026-12-16 10:00:49 | Moragaswewa (Deduru Oya) | 2.51 | 🟢 Normal | -0.054 |  |
| 2026-12-16 08:04:50 | Thawalama (Gin Ganga) | 2.00 | 🟢 Normal | -0.058 |  |
| 2026-12-16 10:02:54 | Ellagawa (Kalu Ganga) | 6.52 | 🟢 Normal | -0.061 |  |
| 2026-12-16 10:02:59 | Glencourse (Kelani Ganga) | 10.58 | 🟢 Normal | -0.061 |  |
| 2026-12-16 10:02:27 | Hanwella (Kelani Ganga) | 2.79 | 🟢 Normal | -0.061 |  |
| 2026-12-16 09:04:03 | Giriulla (Maha Oya) | 1.98 | 🟢 Normal | -0.062 |  |
| 2026-12-16 09:04:53 | Rathnapura (Kalu Ganga) | 2.19 | 🟢 Normal | -0.068 |  |
| 2026-12-16 10:02:41 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.070 |  |
| 2026-12-16 09:06:10 | Nagalagam Street (Kelani Ganga) | 0.50 | 🟢 Normal | -0.086 |  |
| 2026-12-16 09:07:14 | Magura (Kalu Ganga) | 1.94 | 🟢 Normal | -0.142 |  |
| 2026-12-16 09:02:03 | Moraketiya (Walawe Ganga) | 1.95 | 🟢 Normal | -1.359 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)