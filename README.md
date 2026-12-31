# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_02:10:01-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,040 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 02:10:01 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:09:06 | Panadugama (Nilwala Ganga) | 3.00 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:08:23 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:07:14 | Moraketiya (Walawe Ganga) | 1.58 | 🟢 Normal | -54.794 |  |
| 2027-01-01 02:06:50 | Hanwella (Kelani Ganga) | 0.74 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 02:06:37 | Rathnapura (Kalu Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:06:22 | Moragaswewa (Deduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:05:38 | Badalgama (Maha Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:04:45 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.892 | 🔺 Rising |
| 2027-01-01 02:04:24 | Ellagawa (Kalu Ganga) | 4.82 | 🟢 Normal | -0.018 |  |
| 2027-01-01 02:04:01 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2027-01-01 02:03:46 | Thawalama (Gin Ganga) | 2.45 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 02:03:34 | Siyambalanduwa (Heda Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:03:32 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:03:23 | Horowpothana (Yan Oya) | 2.39 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:03:23 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:03:12 | Glencourse (Kelani Ganga) | 9.21 | 🟢 Normal | -0.020 |  |
| 2027-01-01 02:03:01 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 02:02:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.41 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2027-01-01 02:02:52 | Moragaswewa (Deduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:02:43 | Baddegama (Gin Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:02:37 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:02:21 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.032 |  |
| 2027-01-01 02:02:02 | Nakkala (Kumbukkan Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:01:53 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:01:45 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:01:43 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:01:32 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | -0.022 |  |
| 2027-01-01 02:01:23 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:01:22 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | -0.012 |  |
| 2027-01-01 02:01:17 | Moraketiya (Walawe Ganga) | 7.01 | 🔴 Major Flood | -54.794 |  |
| 2027-01-01 02:00:44 | Manampitiya (Mahaweli Ganga) | 2.55 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:00:21 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 02:04:45 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.892 | 🔺 Rising |
| 2027-01-01 01:11:55 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.578 | 🔺 Rising |
| 2027-01-01 02:02:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.41 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2027-01-01 02:04:01 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2027-01-01 00:00:25 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2027-01-01 02:06:50 | Hanwella (Kelani Ganga) | 0.74 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 02:03:46 | Thawalama (Gin Ganga) | 2.45 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-01 02:03:01 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 02:00:21 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:06:22 | Moragaswewa (Deduru Oya) | 0.86 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:03:23 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:03:23 | Horowpothana (Yan Oya) | 2.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:02:37 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:02:43 | Baddegama (Gin Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:01:53 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:08:23 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:05:38 | Badalgama (Maha Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:10:01 | Holombuwa (Kelani Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:00:44 | Manampitiya (Mahaweli Ganga) | 2.55 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:03:32 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 02:01:45 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2027-01-01 01:03:04 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2027-01-01 01:09:44 | Thanamalwila (Kirindi Oya) | 1.52 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:09:06 | Panadugama (Nilwala Ganga) | 3.00 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:01:43 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:06:37 | Rathnapura (Kalu Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:02:02 | Nakkala (Kumbukkan Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:01:23 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:03:34 | Siyambalanduwa (Heda Oya) | 1.37 | 🟢 Normal | -0.010 |  |
| 2027-01-01 02:01:22 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | -0.012 |  |
| 2027-01-01 02:04:24 | Ellagawa (Kalu Ganga) | 4.82 | 🟢 Normal | -0.018 |  |
| 2027-01-01 02:03:12 | Glencourse (Kelani Ganga) | 9.21 | 🟢 Normal | -0.020 |  |
| 2027-01-01 02:01:32 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | -0.022 |  |
| 2027-01-01 02:02:21 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.032 |  |
| 2027-01-01 00:07:01 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.053 |  |
| 2026-12-31 18:00:51 | Weraganthota (Mahaweli Ganga) | -0.61 | 🟢 Normal | -7.875 |  |
| 2027-01-01 02:07:14 | Moraketiya (Walawe Ganga) | 1.58 | 🟢 Normal | -54.794 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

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

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)