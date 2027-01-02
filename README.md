# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_05:23:58-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **359,035 measurements** from **39** stations.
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
| 2027-01-02 05:23:58 | Panadugama (Nilwala Ganga) | 2.69 | 🟢 Normal | -1.565 |  |
| 2027-01-02 05:23:35 | Panadugama (Nilwala Ganga) | 2.70 | 🟢 Normal | -1.565 |  |
| 2027-01-02 05:21:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.21 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2027-01-02 05:19:58 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:19:44 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | -0.008 |  |
| 2027-01-02 05:12:03 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:12:02 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:11:56 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:11:32 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:11:12 | Holombuwa (Kelani Ganga) | 0.38 | 🟢 Normal | -0.019 |  |
| 2027-01-02 05:11:11 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:09:39 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | -0.036 |  |
| 2027-01-02 05:09:09 | Katharagama (Menik Ganga) | 0.39 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2027-01-02 05:08:36 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:07:08 | Hanwella (Kelani Ganga) | 0.65 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2027-01-02 05:06:59 | Peradeniya (Mahaweli Ganga) | 1.76 | 🟢 Normal | -162.000 |  |
| 2027-01-02 05:06:58 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.171 |  |
| 2027-01-02 05:06:57 | Peradeniya (Mahaweli Ganga) | 1.85 | 🟢 Normal | -162.000 |  |
| 2027-01-02 05:06:47 | Rathnapura (Kalu Ganga) | 1.11 | 🟢 Normal | -0.011 |  |
| 2027-01-02 05:06:13 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 05:05:21 | Thawalama (Gin Ganga) | 1.48 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 05:04:27 | Giriulla (Maha Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:04:07 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:03:21 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:03:10 | Manampitiya (Mahaweli Ganga) | 2.39 | 🟢 Normal | -0.041 |  |
| 2027-01-02 05:02:04 | Moragaswewa (Deduru Oya) | 0.38 | 🟢 Normal | -0.010 |  |
| 2027-01-02 05:02:00 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:02:00 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:01:50 | Padiyathalawa (Maduru Oya) | 1.22 | 🟢 Normal | -0.015 |  |
| 2027-01-02 05:01:27 | Nakkala (Kumbukkan Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:01:22 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:01:16 | Ellagawa (Kalu Ganga) | 4.55 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:01:15 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2027-01-02 05:01:01 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 05:00:56 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:00:42 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2027-01-02 05:00:42 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:00:31 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | 0.000 |  |
| 2027-01-02 04:55:20 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 18:02:45 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | 0.198 | 🔺 Rising |
| 2027-01-02 05:09:09 | Katharagama (Menik Ganga) | 0.39 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2027-01-02 05:00:42 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2027-01-02 05:07:08 | Hanwella (Kelani Ganga) | 0.65 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2027-01-02 05:21:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.21 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2027-01-02 05:06:13 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 05:05:21 | Thawalama (Gin Ganga) | 1.48 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 05:01:01 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 05:01:27 | Nakkala (Kumbukkan Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:00:56 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:00:42 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:04:27 | Giriulla (Maha Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:02:00 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:00:10 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | 0.000 |  |
| 2027-01-02 04:02:43 | Pitabeddara (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2027-01-02 04:06:05 | Norwood (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:19:58 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:01:16 | Ellagawa (Kalu Ganga) | 4.55 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:08:36 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:00:31 | Glencourse (Kelani Ganga) | 9.20 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:03:21 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:04:07 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:11:56 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:01:22 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:12:03 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:19:44 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | -0.008 |  |
| 2027-01-02 05:01:15 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2027-01-02 05:02:04 | Moragaswewa (Deduru Oya) | 0.38 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:00:07 | Thanthirimale (Malwathu Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2027-01-02 05:06:47 | Rathnapura (Kalu Ganga) | 1.11 | 🟢 Normal | -0.011 |  |
| 2027-01-02 05:01:50 | Padiyathalawa (Maduru Oya) | 1.22 | 🟢 Normal | -0.015 |  |
| 2027-01-02 05:11:12 | Holombuwa (Kelani Ganga) | 0.38 | 🟢 Normal | -0.019 |  |
| 2027-01-02 04:05:16 | Baddegama (Gin Ganga) | 1.28 | 🟢 Normal | -0.020 |  |
| 2027-01-02 04:04:01 | Magura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.032 |  |
| 2027-01-02 05:09:39 | Dunamale (Aththanagalu Oya) | 1.48 | 🟢 Normal | -0.036 |  |
| 2027-01-02 05:03:10 | Manampitiya (Mahaweli Ganga) | 2.39 | 🟢 Normal | -0.041 |  |
| 2027-01-02 05:06:58 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.171 |  |
| 2027-01-02 05:23:58 | Panadugama (Nilwala Ganga) | 2.69 | 🟢 Normal | -1.565 |  |
| 2027-01-02 05:06:59 | Peradeniya (Mahaweli Ganga) | 1.76 | 🟢 Normal | -162.000 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)