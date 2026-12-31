# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_00:23:27-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,972 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 00:23:27 | Thawalama (Gin Ganga) | 2.38 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2027-01-01 00:14:10 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2027-01-01 00:09:34 | Peradeniya (Mahaweli Ganga) | 2.01 | 🟢 Normal | -0.011 |  |
| 2027-01-01 00:09:06 | Hanwella (Kelani Ganga) | 0.71 | 🟢 Normal | -0.019 |  |
| 2027-01-01 00:07:43 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 39.740 | 🔺 Rising |
| 2027-01-01 00:07:40 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:07:34 | Glencourse (Kelani Ganga) | 9.23 | 🟢 Normal | 0.137 | 🔺 Rising |
| 2027-01-01 00:07:32 | Thanamalwila (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:07:01 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.053 |  |
| 2027-01-01 00:06:59 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:06:49 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:06:42 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:06:17 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:05:59 | Panadugama (Nilwala Ganga) | 3.02 | 🟢 Normal | -36.000 |  |
| 2027-01-01 00:05:58 | Panadugama (Nilwala Ganga) | 3.03 | 🟢 Normal | -36.000 |  |
| 2027-01-01 00:05:47 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:05:09 | Moraketiya (Walawe Ganga) | 0.10 | 🟢 Normal | 39.740 | 🔺 Rising |
| 2027-01-01 00:05:05 | Baddegama (Gin Ganga) | 1.71 | 🟢 Normal | -0.011 |  |
| 2027-01-01 00:04:56 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:04:23 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:04:22 | Badalgama (Maha Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:04:16 | Rathnapura (Kalu Ganga) | 1.36 | 🟢 Normal | -0.023 |  |
| 2027-01-01 00:04:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.28 | 🟢 Normal | -0.635 |  |
| 2027-01-01 00:03:54 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2027-01-01 00:03:54 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:03:52 | Siyambalanduwa (Heda Oya) | 1.38 | 🟢 Normal | -0.010 |  |
| 2027-01-01 00:03:40 | Norwood (Kelani Ganga) | 0.07 | 🟢 Normal | -0.776 |  |
| 2027-01-01 00:03:21 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:03:21 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:03:16 | Manampitiya (Mahaweli Ganga) | 2.55 | 🟢 Normal | -0.010 |  |
| 2027-01-01 00:02:42 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:02:22 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.030 |  |
| 2027-01-01 00:02:19 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:02:08 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | -0.011 |  |
| 2027-01-01 00:01:36 | Ellagawa (Kalu Ganga) | 4.86 | 🟢 Normal | -0.020 |  |
| 2027-01-01 00:01:29 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:01:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.31 | 🟢 Normal | -0.635 |  |
| 2027-01-01 00:01:16 | Moragaswewa (Deduru Oya) | 0.93 | 🟢 Normal | -0.010 |  |
| 2027-01-01 00:00:25 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2027-01-01 00:00:07 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 23:58:59 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 00:07:43 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 39.740 | 🔺 Rising |
| 2027-01-01 00:07:34 | Glencourse (Kelani Ganga) | 9.23 | 🟢 Normal | 0.137 | 🔺 Rising |
| 2027-01-01 00:23:27 | Thawalama (Gin Ganga) | 2.38 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-31 23:02:28 | Dunamale (Aththanagalu Oya) | 1.78 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2027-01-01 00:14:10 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2027-01-01 00:00:25 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2027-01-01 00:03:21 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:00:07 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:02:19 | Nakkala (Kumbukkan Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:02:42 | Nawalapitiya (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:06:59 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:04:23 | Horowpothana (Yan Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:03:54 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:06:42 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:04:56 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:06:49 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:04:22 | Badalgama (Maha Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:07:40 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:03:21 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:01:29 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:07:32 | Thanamalwila (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2027-01-01 00:03:52 | Siyambalanduwa (Heda Oya) | 1.38 | 🟢 Normal | -0.010 |  |
| 2027-01-01 00:03:54 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2027-01-01 00:03:16 | Manampitiya (Mahaweli Ganga) | 2.55 | 🟢 Normal | -0.010 |  |
| 2027-01-01 00:01:16 | Moragaswewa (Deduru Oya) | 0.93 | 🟢 Normal | -0.010 |  |
| 2027-01-01 00:05:05 | Baddegama (Gin Ganga) | 1.71 | 🟢 Normal | -0.011 |  |
| 2027-01-01 00:02:08 | Giriulla (Maha Oya) | 1.11 | 🟢 Normal | -0.011 |  |
| 2027-01-01 00:09:34 | Peradeniya (Mahaweli Ganga) | 2.01 | 🟢 Normal | -0.011 |  |
| 2027-01-01 00:09:06 | Hanwella (Kelani Ganga) | 0.71 | 🟢 Normal | -0.019 |  |
| 2027-01-01 00:01:36 | Ellagawa (Kalu Ganga) | 4.86 | 🟢 Normal | -0.020 |  |
| 2027-01-01 00:04:16 | Rathnapura (Kalu Ganga) | 1.36 | 🟢 Normal | -0.023 |  |
| 2027-01-01 00:02:22 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.030 |  |
| 2027-01-01 00:07:01 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.053 |  |
| 2027-01-01 00:04:07 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.28 | 🟢 Normal | -0.635 |  |
| 2027-01-01 00:03:40 | Norwood (Kelani Ganga) | 0.07 | 🟢 Normal | -0.776 |  |
| 2026-12-31 18:00:51 | Weraganthota (Mahaweli Ganga) | -0.61 | 🟢 Normal | -7.875 |  |
| 2027-01-01 00:05:59 | Panadugama (Nilwala Ganga) | 3.02 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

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

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)