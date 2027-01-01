# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_06:18:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,184 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 06:18:10 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:17:37 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:15:23 | Horowpothana (Yan Oya) | 2.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:14:55 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:10:33 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:10:11 | Baddegama (Gin Ganga) | 1.78 | 🟢 Normal | 0.160 | 🔺 Rising |
| 2027-01-01 06:09:38 | Hanwella (Kelani Ganga) | 0.91 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-01 06:09:36 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:08:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | -0.223 |  |
| 2027-01-01 06:07:03 | Thaldena (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2027-01-01 06:07:00 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:06:56 | Ellagawa (Kalu Ganga) | 4.65 | 🟢 Normal | -0.009 |  |
| 2027-01-01 06:06:53 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:06:41 | Peradeniya (Mahaweli Ganga) | 1.82 | 🟢 Normal | -0.039 |  |
| 2027-01-01 06:05:58 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:05:41 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.019 |  |
| 2027-01-01 06:05:30 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:04:32 | Weraganthota (Mahaweli Ganga) | -0.51 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2027-01-01 06:04:13 | Magura (Kalu Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:04:08 | Rathnapura (Kalu Ganga) | 1.29 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:04:00 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:03:54 | Kithulgala (Kelani Ganga) | 1.40 | 🟢 Normal | 0.177 | 🔺 Rising |
| 2027-01-01 06:03:53 | Moragaswewa (Deduru Oya) | 0.52 | 🟢 Normal | -0.068 |  |
| 2027-01-01 06:03:23 | Siyambalanduwa (Heda Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:03:14 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:03:10 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | -0.268 |  |
| 2027-01-01 06:02:52 | Glencourse (Kelani Ganga) | 9.25 | 🟢 Normal | -0.092 |  |
| 2027-01-01 06:02:40 | Nakkala (Kumbukkan Oya) | 1.63 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2027-01-01 06:02:30 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:02:30 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 06:02:29 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:02:12 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2027-01-01 06:01:59 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:01:54 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:01:38 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:01:28 | Manampitiya (Mahaweli Ganga) | 2.57 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 06:01:14 | Magura (Kalu Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:00:55 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2027-01-01 05:57:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.48 | 🟢 Normal | -0.223 |  |
| 2027-01-01 05:55:11 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.160 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 06:03:54 | Kithulgala (Kelani Ganga) | 1.40 | 🟢 Normal | 0.177 | 🔺 Rising |
| 2027-01-01 06:10:11 | Baddegama (Gin Ganga) | 1.78 | 🟢 Normal | 0.160 | 🔺 Rising |
| 2027-01-01 06:02:12 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2027-01-01 06:02:40 | Nakkala (Kumbukkan Oya) | 1.63 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2027-01-01 06:09:38 | Hanwella (Kelani Ganga) | 0.91 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-01 06:00:55 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2027-01-01 06:07:03 | Thaldena (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2027-01-01 06:02:30 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 06:01:28 | Manampitiya (Mahaweli Ganga) | 2.57 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 06:04:32 | Weraganthota (Mahaweli Ganga) | -0.51 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2027-01-01 06:02:29 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:01:54 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:05:30 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:01:59 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:15:23 | Horowpothana (Yan Oya) | 2.38 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:04:13 | Magura (Kalu Ganga) | 1.52 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:07:00 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:01:38 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:06:53 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:09:36 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:02:30 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:04:00 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:05:58 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:17:37 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 06:06:56 | Ellagawa (Kalu Ganga) | 4.65 | 🟢 Normal | -0.009 |  |
| 2027-01-01 06:10:33 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:14:55 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:04:08 | Rathnapura (Kalu Ganga) | 1.29 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:18:10 | Panadugama (Nilwala Ganga) | 2.98 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:03:14 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:03:23 | Siyambalanduwa (Heda Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2027-01-01 06:05:41 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.019 |  |
| 2027-01-01 06:06:41 | Peradeniya (Mahaweli Ganga) | 1.82 | 🟢 Normal | -0.039 |  |
| 2027-01-01 06:03:53 | Moragaswewa (Deduru Oya) | 0.52 | 🟢 Normal | -0.068 |  |
| 2027-01-01 06:02:52 | Glencourse (Kelani Ganga) | 9.25 | 🟢 Normal | -0.092 |  |
| 2027-01-01 06:08:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | -0.223 |  |
| 2027-01-01 06:03:10 | Thawalama (Gin Ganga) | 1.97 | 🟢 Normal | -0.268 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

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

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)