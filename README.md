# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--18_08:25:14-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,713 measurements** from **39** stations.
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
| 2026-12-18 08:25:14 | Urawa (Nilwala Ganga) | 0.87 | 🟢 Normal | -0.009 |  |
| 2026-12-18 08:11:48 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-18 08:11:02 | Baddegama (Gin Ganga) | 1.14 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-18 08:08:53 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | -0.036 |  |
| 2026-12-18 08:07:14 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:07:05 | Rathnapura (Kalu Ganga) | 1.36 | 🟢 Normal | -0.011 |  |
| 2026-12-18 08:06:36 | Thanamalwila (Kirindi Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:06:28 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-18 08:06:26 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:05:26 | Holombuwa (Kelani Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:05:11 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:04:59 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 08:04:56 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:04:51 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | -0.048 |  |
| 2026-12-18 08:04:40 | Manampitiya (Mahaweli Ganga) | 2.33 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-18 08:04:28 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:04:26 | Giriulla (Maha Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:04:19 | Moraketiya (Walawe Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:03:50 | Panadugama (Nilwala Ganga) | 3.11 | 🟢 Normal | -0.014 |  |
| 2026-12-18 08:03:42 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 08:03:39 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:03:19 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 08:02:58 | Weraganthota (Mahaweli Ganga) | -1.09 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-18 08:02:51 | Padiyathalawa (Maduru Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:02:46 | Peradeniya (Mahaweli Ganga) | 2.63 | 🟢 Normal | -0.020 |  |
| 2026-12-18 08:02:38 | Hanwella (Kelani Ganga) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-18 08:02:30 | Padiyathalawa (Maduru Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:02:30 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:02:25 | Magura (Kalu Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:02:23 | Moragaswewa (Deduru Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:02:21 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:02:09 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:02:08 | Badalgama (Maha Oya) | 2.70 | 🟢 Normal | -0.011 |  |
| 2026-12-18 08:02:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.47 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-18 08:02:02 | Nakkala (Kumbukkan Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:01:55 | Ellagawa (Kalu Ganga) | 5.00 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:01:49 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:01:29 | Nagalagam Street (Kelani Ganga) | 0.47 | 🟢 Normal | -0.015 |  |
| 2026-12-18 08:00:26 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | -0.045 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 08:02:58 | Weraganthota (Mahaweli Ganga) | -1.09 | 🟢 Normal | 0.127 | 🔺 Rising |
| 2026-12-18 08:11:48 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-18 08:02:05 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.47 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-18 08:11:02 | Baddegama (Gin Ganga) | 1.14 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-18 08:04:40 | Manampitiya (Mahaweli Ganga) | 2.33 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2026-12-18 08:03:42 | Putupaula (Kalu Ganga) | 0.66 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-18 08:03:19 | Thaldena (Mahaweli Ganga) | 0.73 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 08:04:59 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 08:04:56 | Wellawaya (Kirindi Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:02:02 | Nakkala (Kumbukkan Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:02:23 | Moragaswewa (Deduru Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:01:49 | Nawalapitiya (Mahaweli Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:02:09 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:04:26 | Giriulla (Maha Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2026-12-18 07:06:49 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:02:25 | Magura (Kalu Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:04:28 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:05:11 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:07:14 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:01:55 | Ellagawa (Kalu Ganga) | 5.00 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:02:51 | Padiyathalawa (Maduru Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:04:19 | Moraketiya (Walawe Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:06:26 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:05:26 | Holombuwa (Kelani Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:03:39 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:02:21 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:02:30 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:06:36 | Thanamalwila (Kirindi Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-18 08:25:14 | Urawa (Nilwala Ganga) | 0.87 | 🟢 Normal | -0.009 |  |
| 2026-12-18 08:06:28 | Thawalama (Gin Ganga) | 1.52 | 🟢 Normal | -0.010 |  |
| 2026-12-18 08:02:38 | Hanwella (Kelani Ganga) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-18 08:02:08 | Badalgama (Maha Oya) | 2.70 | 🟢 Normal | -0.011 |  |
| 2026-12-18 08:07:05 | Rathnapura (Kalu Ganga) | 1.36 | 🟢 Normal | -0.011 |  |
| 2026-12-18 08:03:50 | Panadugama (Nilwala Ganga) | 3.11 | 🟢 Normal | -0.014 |  |
| 2026-12-18 08:01:29 | Nagalagam Street (Kelani Ganga) | 0.47 | 🟢 Normal | -0.015 |  |
| 2026-12-18 08:02:46 | Peradeniya (Mahaweli Ganga) | 2.63 | 🟢 Normal | -0.020 |  |
| 2026-12-18 08:08:53 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | -0.036 |  |
| 2026-12-18 08:00:26 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | -0.045 |  |
| 2026-12-18 08:04:51 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | -0.048 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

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

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)