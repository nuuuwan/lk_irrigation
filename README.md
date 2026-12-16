# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_19:02:43-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,327 measurements** from **39** stations.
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
| 2026-12-16 19:02:43 | Dunamale (Aththanagalu Oya) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:02:20 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:02:14 | Glencourse (Kelani Ganga) | 10.15 | 🟢 Normal | -0.062 |  |
| 2026-12-16 19:02:01 | Moragaswewa (Deduru Oya) | 2.23 | 🟢 Normal | -0.061 |  |
| 2026-12-16 19:01:59 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:01:58 | Padiyathalawa (Maduru Oya) | 1.05 | 🟢 Normal | -0.011 |  |
| 2026-12-16 19:01:49 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:01:45 | Thawalama (Gin Ganga) | 1.73 | 🟢 Normal | -0.011 |  |
| 2026-12-16 19:01:40 | Ellagawa (Kalu Ganga) | 5.84 | 🟢 Normal | -0.062 |  |
| 2026-12-16 19:01:35 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-16 19:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:01:19 | Thanamalwila (Kirindi Oya) | 0.95 | 🟢 Normal | -0.030 |  |
| 2026-12-16 19:01:16 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:01:09 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 19:01:04 | Manampitiya (Mahaweli Ganga) | 2.74 | 🟢 Normal | -0.010 |  |
| 2026-12-16 19:00:46 | Nakkala (Kumbukkan Oya) | 1.29 | 🟢 Normal | -0.020 |  |
| 2026-12-16 19:00:21 | Magura (Kalu Ganga) | 1.60 | 🟢 Normal | -0.011 |  |
| 2026-12-16 19:00:18 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:00:12 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | -0.011 |  |
| 2026-12-16 18:59:35 | Wellawaya (Kirindi Oya) | 1.10 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-16 18:58:27 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 18:42:24 | Moragaswewa (Deduru Oya) | 2.25 | 🟢 Normal | -0.061 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 18:02:50 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-16 18:59:35 | Wellawaya (Kirindi Oya) | 1.10 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-16 19:01:35 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-16 18:01:38 | Peradeniya (Mahaweli Ganga) | 3.28 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-16 19:01:09 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 18:03:24 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | 0.005 |  |
| 2026-12-16 18:00:40 | Weraganthota (Mahaweli Ganga) | -0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:01:23 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:01:49 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 18:06:30 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 18:05:46 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:01:59 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:02:20 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 18:02:57 | Deraniyagala (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:01:16 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:02:43 | Dunamale (Aththanagalu Oya) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-12-16 18:04:21 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 18:01:55 | Putupaula (Kalu Ganga) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-16 18:03:49 | Thanthirimale (Malwathu Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-16 18:12:18 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:00:18 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 19:01:04 | Manampitiya (Mahaweli Ganga) | 2.74 | 🟢 Normal | -0.010 |  |
| 2026-12-16 18:02:07 | Giriulla (Maha Oya) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-16 18:03:14 | Holombuwa (Kelani Ganga) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-16 19:00:21 | Magura (Kalu Ganga) | 1.60 | 🟢 Normal | -0.011 |  |
| 2026-12-16 19:01:58 | Padiyathalawa (Maduru Oya) | 1.05 | 🟢 Normal | -0.011 |  |
| 2026-12-16 19:01:45 | Thawalama (Gin Ganga) | 1.73 | 🟢 Normal | -0.011 |  |
| 2026-12-16 19:00:12 | Siyambalanduwa (Heda Oya) | 0.97 | 🟢 Normal | -0.011 |  |
| 2026-12-16 19:00:46 | Nakkala (Kumbukkan Oya) | 1.29 | 🟢 Normal | -0.020 |  |
| 2026-12-16 18:04:10 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | -0.021 |  |
| 2026-12-16 18:03:46 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.023 |  |
| 2026-12-16 19:01:19 | Thanamalwila (Kirindi Oya) | 0.95 | 🟢 Normal | -0.030 |  |
| 2026-12-16 18:05:57 | Hanwella (Kelani Ganga) | 2.32 | 🟢 Normal | -0.048 |  |
| 2026-12-16 18:04:37 | Baddegama (Gin Ganga) | 1.96 | 🟢 Normal | -0.060 |  |
| 2026-12-16 19:02:01 | Moragaswewa (Deduru Oya) | 2.23 | 🟢 Normal | -0.061 |  |
| 2026-12-16 19:02:14 | Glencourse (Kelani Ganga) | 10.15 | 🟢 Normal | -0.062 |  |
| 2026-12-16 19:01:40 | Ellagawa (Kalu Ganga) | 5.84 | 🟢 Normal | -0.062 |  |
| 2026-12-16 18:02:21 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.48 | 🟢 Normal | -0.071 |  |
| 2026-12-16 18:04:20 | Panadugama (Nilwala Ganga) | 3.95 | 🟢 Normal | -0.082 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)