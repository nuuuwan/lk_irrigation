# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_19:02:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **359,565 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **12** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 19:02:53 | Hanwella (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:02:52 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:02:47 | Magura (Kalu Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:02:07 | Horowpothana (Yan Oya) | 2.36 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:02:05 | Siyambalanduwa (Heda Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2027-01-02 19:01:54 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:01:49 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:01:49 | Ellagawa (Kalu Ganga) | 4.45 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:01:32 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:01:29 | Glencourse (Kelani Ganga) | 8.81 | 🟢 Normal | -0.041 |  |
| 2027-01-02 19:00:31 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:00:17 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 18:00:56 | Weraganthota (Mahaweli Ganga) | -0.82 | 🟢 Normal | 0.188 | 🔺 Rising |
| 2027-01-02 18:03:52 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.065 | 🔺 Rising |
| 2027-01-02 18:10:33 | Peradeniya (Mahaweli Ganga) | 1.60 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2027-01-02 18:02:29 | Rathnapura (Kalu Ganga) | 1.11 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-02 18:03:13 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-02 18:00:39 | Putupaula (Kalu Ganga) | 0.35 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2027-01-02 18:01:08 | Thanthirimale (Malwathu Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 18:01:14 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 19:00:17 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:00:31 | Nakkala (Kumbukkan Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:01:49 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:01:32 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 18:05:15 | Giriulla (Maha Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:02:07 | Horowpothana (Yan Oya) | 2.36 | 🟢 Normal | 0.000 |  |
| 2027-01-02 18:04:41 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:02:47 | Magura (Kalu Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 18:04:49 | Pitabeddara (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-02 18:04:16 | Norwood (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:02:53 | Hanwella (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:02:52 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:01:49 | Ellagawa (Kalu Ganga) | 4.45 | 🟢 Normal | 0.000 |  |
| 2027-01-02 18:06:51 | Panadugama (Nilwala Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2027-01-02 18:03:30 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-02 18:03:23 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 18:02:14 | Badalgama (Maha Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2027-01-02 18:06:12 | Urawa (Nilwala Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:01:54 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2027-01-02 18:06:56 | Thalgahagoda (Nilwala Ganga) | 0.24 | 🟢 Normal | -0.009 |  |
| 2027-01-02 18:03:20 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2027-01-02 18:07:11 | Holombuwa (Kelani Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2027-01-02 18:03:16 | Baddegama (Gin Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2027-01-02 19:02:05 | Siyambalanduwa (Heda Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2027-01-02 18:01:44 | Manampitiya (Mahaweli Ganga) | 2.17 | 🟢 Normal | -0.010 |  |
| 2027-01-02 18:01:43 | Moraketiya (Walawe Ganga) | 0.99 | 🟢 Normal | -0.019 |  |
| 2027-01-02 18:01:32 | Moragaswewa (Deduru Oya) | 0.30 | 🟢 Normal | -0.020 |  |
| 2027-01-02 18:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.01 | 🟢 Normal | -0.031 |  |
| 2027-01-02 19:01:29 | Glencourse (Kelani Ganga) | 8.81 | 🟢 Normal | -0.041 |  |
| 2027-01-02 18:01:11 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.071 |  |
| 2027-01-02 18:03:37 | Dunamale (Aththanagalu Oya) | 0.95 | 🟢 Normal | -0.145 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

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

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)