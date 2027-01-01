# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_03:16:38-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,964 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 03:16:38 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | -0.012 |  |
| 2027-01-02 03:13:08 | Holombuwa (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:12:21 | Rathnapura (Kalu Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2027-01-02 03:09:29 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.055 |  |
| 2027-01-02 03:08:02 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2027-01-02 03:07:21 | Magura (Kalu Ganga) | 1.60 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2027-01-02 03:06:32 | Norwood (Kelani Ganga) | 0.66 | 🟢 Normal | -0.011 |  |
| 2027-01-02 03:06:27 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:06:26 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:05:50 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | -0.020 |  |
| 2027-01-02 03:04:41 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:04:34 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:04:14 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:04:03 | Hanwella (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:03:59 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:03:49 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:03:49 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 2.880 | 🔺 Rising |
| 2027-01-02 03:03:27 | Moragaswewa (Deduru Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:03:24 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | 2.880 | 🔺 Rising |
| 2027-01-02 03:02:58 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:02:47 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2027-01-02 03:02:45 | Nakkala (Kumbukkan Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2027-01-02 03:02:37 | Thawalama (Gin Ganga) | 1.47 | 🟢 Normal | -0.012 |  |
| 2027-01-02 03:02:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.17 | 🟢 Normal | 5.143 | 🔺 Rising |
| 2027-01-02 03:02:11 | Manampitiya (Mahaweli Ganga) | 2.46 | 🟢 Normal | -0.031 |  |
| 2027-01-02 03:01:57 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:01:46 | Ellagawa (Kalu Ganga) | 4.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:01:39 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:01:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.10 | 🟢 Normal | 5.143 | 🔺 Rising |
| 2027-01-02 03:01:29 | Pitabeddara (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:01:04 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:00:45 | Thalgahagoda (Nilwala Ganga) | 0.44 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2027-01-02 03:00:12 | Peradeniya (Mahaweli Ganga) | 1.96 | 🟢 Normal | -0.065 |  |
| 2027-01-02 02:58:36 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 03:02:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.17 | 🟢 Normal | 5.143 | 🔺 Rising |
| 2027-01-02 03:03:49 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 2.880 | 🔺 Rising |
| 2027-01-01 18:02:45 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | 0.198 | 🔺 Rising |
| 2027-01-01 23:07:26 | Putupaula (Kalu Ganga) | 0.52 | 🟢 Normal | 0.087 | 🔺 Rising |
| 2027-01-02 03:02:47 | Glencourse (Kelani Ganga) | 9.19 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2027-01-02 03:00:45 | Thalgahagoda (Nilwala Ganga) | 0.44 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2027-01-02 03:07:21 | Magura (Kalu Ganga) | 1.60 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2027-01-02 03:08:02 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2027-01-02 03:01:04 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:03:27 | Moragaswewa (Deduru Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:04:14 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-02 01:17:08 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:02:58 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-02 01:44:09 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:00:10 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:01:29 | Pitabeddara (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:04:03 | Hanwella (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:01:46 | Ellagawa (Kalu Ganga) | 4.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:01:39 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:04:34 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:06:27 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:04:41 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:03:59 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:13:08 | Holombuwa (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:03:43 | Urawa (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:01:57 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:03:49 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 03:02:45 | Nakkala (Kumbukkan Oya) | 1.54 | 🟢 Normal | -0.010 |  |
| 2027-01-02 03:12:21 | Rathnapura (Kalu Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:00:07 | Thanthirimale (Malwathu Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2027-01-02 03:06:32 | Norwood (Kelani Ganga) | 0.66 | 🟢 Normal | -0.011 |  |
| 2027-01-02 03:16:38 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | -0.012 |  |
| 2027-01-02 03:02:37 | Thawalama (Gin Ganga) | 1.47 | 🟢 Normal | -0.012 |  |
| 2027-01-01 23:24:01 | Panadugama (Nilwala Ganga) | 2.80 | 🟢 Normal | -0.016 |  |
| 2027-01-02 02:11:08 | Dunamale (Aththanagalu Oya) | 1.58 | 🟢 Normal | -0.018 |  |
| 2027-01-02 03:05:50 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | -0.020 |  |
| 2027-01-02 03:02:11 | Manampitiya (Mahaweli Ganga) | 2.46 | 🟢 Normal | -0.031 |  |
| 2027-01-02 03:09:29 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.055 |  |
| 2027-01-02 03:00:12 | Peradeniya (Mahaweli Ganga) | 1.96 | 🟢 Normal | -0.065 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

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

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)