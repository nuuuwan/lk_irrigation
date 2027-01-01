# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_02:29:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,930 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **32** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 02:29:10 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:24:33 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:14:17 | Peradeniya (Mahaweli Ganga) | 2.01 | 🟢 Normal | -0.058 |  |
| 2027-01-02 02:11:57 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:11:56 | Thawalama (Gin Ganga) | 1.48 | 🟢 Normal | -0.008 |  |
| 2027-01-02 02:11:08 | Dunamale (Aththanagalu Oya) | 1.58 | 🟢 Normal | -0.018 |  |
| 2027-01-02 02:10:29 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:10:28 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:10:27 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:05:55 | Thalgahagoda (Nilwala Ganga) | 0.42 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2027-01-02 02:05:39 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | -0.012 |  |
| 2027-01-02 02:05:05 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | -0.021 |  |
| 2027-01-02 02:04:50 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 02:04:29 | Manampitiya (Mahaweli Ganga) | 2.49 | 🟢 Normal | -0.077 |  |
| 2027-01-02 02:03:44 | Magura (Kalu Ganga) | 1.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2027-01-02 02:03:43 | Urawa (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:03:18 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.107 |  |
| 2027-01-02 02:03:08 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:03:00 | Hanwella (Kelani Ganga) | 0.61 | 🟢 Normal | -0.021 |  |
| 2027-01-02 02:02:57 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:02:44 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:02:44 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:02:37 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:02:33 | Holombuwa (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:02:26 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:02:02 | Moragaswewa (Deduru Oya) | 0.39 | 🟢 Normal | -0.010 |  |
| 2027-01-02 02:01:36 | Ellagawa (Kalu Ganga) | 4.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:01:24 | Pitabeddara (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:01:23 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:01:13 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:01:01 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:00:41 | Glencourse (Kelani Ganga) | 9.15 | 🟢 Normal | -0.101 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 18:02:45 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | 0.198 | 🔺 Rising |
| 2027-01-02 01:03:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.06 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2027-01-01 23:07:26 | Putupaula (Kalu Ganga) | 0.52 | 🟢 Normal | 0.087 | 🔺 Rising |
| 2027-01-02 02:05:55 | Thalgahagoda (Nilwala Ganga) | 0.42 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2027-01-02 02:03:44 | Magura (Kalu Ganga) | 1.58 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2027-01-02 02:04:50 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 02:24:33 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:10:29 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:01:13 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:01:01 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2027-01-02 01:17:08 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:29:10 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-02 01:44:09 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:00:10 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:01:24 | Pitabeddara (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2027-01-02 00:23:23 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2027-01-02 01:06:43 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:01:36 | Ellagawa (Kalu Ganga) | 4.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:02:44 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:02:37 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:03:08 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:02:33 | Holombuwa (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:11:57 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:03:43 | Urawa (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:01:23 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:02:57 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 02:11:56 | Thawalama (Gin Ganga) | 1.48 | 🟢 Normal | -0.008 |  |
| 2027-01-02 02:02:02 | Moragaswewa (Deduru Oya) | 0.39 | 🟢 Normal | -0.010 |  |
| 2027-01-02 01:03:50 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:00:07 | Thanthirimale (Malwathu Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2027-01-02 02:05:39 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | -0.012 |  |
| 2027-01-01 23:24:01 | Panadugama (Nilwala Ganga) | 2.80 | 🟢 Normal | -0.016 |  |
| 2027-01-02 02:11:08 | Dunamale (Aththanagalu Oya) | 1.58 | 🟢 Normal | -0.018 |  |
| 2027-01-02 02:03:00 | Hanwella (Kelani Ganga) | 0.61 | 🟢 Normal | -0.021 |  |
| 2027-01-02 02:05:05 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | -0.021 |  |
| 2027-01-02 02:14:17 | Peradeniya (Mahaweli Ganga) | 2.01 | 🟢 Normal | -0.058 |  |
| 2027-01-02 02:04:29 | Manampitiya (Mahaweli Ganga) | 2.49 | 🟢 Normal | -0.077 |  |
| 2027-01-02 02:00:41 | Glencourse (Kelani Ganga) | 9.15 | 🟢 Normal | -0.101 |  |
| 2027-01-02 02:03:18 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.107 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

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

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)