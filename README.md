# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_15:27:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **359,432 measurements** from **39** stations.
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
| 2027-01-02 15:27:07 | Urawa (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:12:59 | Thawalama (Gin Ganga) | 1.40 | 🟢 Normal | -0.017 |  |
| 2027-01-02 15:10:16 | Urawa (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:07:49 | Norwood (Kelani Ganga) | 0.66 | 🟢 Normal | -0.010 |  |
| 2027-01-02 15:07:08 | Holombuwa (Kelani Ganga) | 0.41 | 🟢 Normal | -0.019 |  |
| 2027-01-02 15:06:43 | Rathnapura (Kalu Ganga) | 1.00 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2027-01-02 15:06:39 | Thanamalwila (Kirindi Oya) | 1.17 | 🟢 Normal | -0.018 |  |
| 2027-01-02 15:06:35 | Panadugama (Nilwala Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:06:17 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:05:30 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2027-01-02 15:05:23 | Magura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.021 |  |
| 2027-01-02 15:04:53 | Moragaswewa (Deduru Oya) | 0.34 | 🟢 Normal | -0.010 |  |
| 2027-01-02 15:04:09 | Glencourse (Kelani Ganga) | 8.90 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:04:04 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:03:53 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:03:47 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:03:42 | Baddegama (Gin Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:03:40 | Baddegama (Gin Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:03:34 | Weraganthota (Mahaweli Ganga) | -0.72 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2027-01-02 15:03:23 | Badalgama (Maha Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:03:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.12 | 🟢 Normal | -0.030 |  |
| 2027-01-02 15:03:01 | Horowpothana (Yan Oya) | 2.39 | 🟢 Normal | -0.010 |  |
| 2027-01-02 15:02:57 | Hanwella (Kelani Ganga) | 0.65 | 🟢 Normal | -0.020 |  |
| 2027-01-02 15:02:44 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:02:35 | Peradeniya (Mahaweli Ganga) | 1.50 | 🟢 Normal | -0.086 |  |
| 2027-01-02 15:02:19 | Ellagawa (Kalu Ganga) | 4.47 | 🟢 Normal | -0.010 |  |
| 2027-01-02 15:02:15 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-02 15:02:11 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | -0.023 |  |
| 2027-01-02 15:02:08 | Dunamale (Aththanagalu Oya) | 1.27 | 🟢 Normal | -0.015 |  |
| 2027-01-02 15:01:56 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2027-01-02 15:01:44 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:01:39 | Manampitiya (Mahaweli Ganga) | 2.22 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:01:37 | Pitabeddara (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:01:28 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:01:28 | Giriulla (Maha Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:01:25 | Thalgahagoda (Nilwala Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:01:22 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:01:14 | Putupaula (Kalu Ganga) | 0.34 | 🟢 Normal | -0.010 |  |
| 2027-01-02 15:00:36 | Nakkala (Kumbukkan Oya) | 1.45 | 🟢 Normal | -0.010 |  |
| 2027-01-02 15:00:35 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 15:03:34 | Weraganthota (Mahaweli Ganga) | -0.72 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2027-01-02 15:06:43 | Rathnapura (Kalu Ganga) | 1.00 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2027-01-02 15:05:30 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2027-01-02 15:02:15 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-02 13:03:44 | Thanthirimale (Malwathu Oya) | 1.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 15:01:28 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:01:22 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:01:28 | Giriulla (Maha Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:04:04 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:01:37 | Pitabeddara (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:03:53 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:03:42 | Baddegama (Gin Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:06:35 | Panadugama (Nilwala Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:01:44 | Padiyathalawa (Maduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:04:09 | Glencourse (Kelani Ganga) | 8.90 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:06:17 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:00:35 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:03:47 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:03:23 | Badalgama (Maha Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:01:39 | Manampitiya (Mahaweli Ganga) | 2.22 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:27:07 | Urawa (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:01:25 | Thalgahagoda (Nilwala Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:02:44 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 15:04:53 | Moragaswewa (Deduru Oya) | 0.34 | 🟢 Normal | -0.010 |  |
| 2027-01-02 15:07:49 | Norwood (Kelani Ganga) | 0.66 | 🟢 Normal | -0.010 |  |
| 2027-01-02 15:00:36 | Nakkala (Kumbukkan Oya) | 1.45 | 🟢 Normal | -0.010 |  |
| 2027-01-02 15:02:19 | Ellagawa (Kalu Ganga) | 4.47 | 🟢 Normal | -0.010 |  |
| 2027-01-02 15:03:01 | Horowpothana (Yan Oya) | 2.39 | 🟢 Normal | -0.010 |  |
| 2027-01-02 15:01:56 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2027-01-02 15:01:14 | Putupaula (Kalu Ganga) | 0.34 | 🟢 Normal | -0.010 |  |
| 2027-01-02 15:02:08 | Dunamale (Aththanagalu Oya) | 1.27 | 🟢 Normal | -0.015 |  |
| 2027-01-02 15:12:59 | Thawalama (Gin Ganga) | 1.40 | 🟢 Normal | -0.017 |  |
| 2027-01-02 15:06:39 | Thanamalwila (Kirindi Oya) | 1.17 | 🟢 Normal | -0.018 |  |
| 2027-01-02 15:07:08 | Holombuwa (Kelani Ganga) | 0.41 | 🟢 Normal | -0.019 |  |
| 2027-01-02 15:02:57 | Hanwella (Kelani Ganga) | 0.65 | 🟢 Normal | -0.020 |  |
| 2027-01-02 15:05:23 | Magura (Kalu Ganga) | 1.45 | 🟢 Normal | -0.021 |  |
| 2027-01-02 15:02:11 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | -0.023 |  |
| 2027-01-02 15:03:18 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.12 | 🟢 Normal | -0.030 |  |
| 2027-01-02 15:02:35 | Peradeniya (Mahaweli Ganga) | 1.50 | 🟢 Normal | -0.086 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)