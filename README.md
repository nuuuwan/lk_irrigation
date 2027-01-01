# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_01:02:52-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,879 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **13** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 01:02:52 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 01:02:25 | Moragaswewa (Deduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 01:02:19 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-02 01:02:10 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-02 01:01:57 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | -0.051 |  |
| 2027-01-02 01:01:52 | Manampitiya (Mahaweli Ganga) | 2.57 | 🟢 Normal | -0.021 |  |
| 2027-01-02 01:01:45 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2027-01-02 01:01:25 | Ellagawa (Kalu Ganga) | 4.56 | 🟢 Normal | -0.010 |  |
| 2027-01-02 01:01:09 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | -0.011 |  |
| 2027-01-02 01:01:06 | Glencourse (Kelani Ganga) | 9.25 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2027-01-02 01:00:49 | Thawalama (Gin Ganga) | 1.49 | 🟢 Normal | -0.032 |  |
| 2027-01-02 00:43:54 | Thalgahagoda (Nilwala Ganga) | 0.38 | 🟢 Normal | -0.008 |  |
| 2027-01-02 00:37:16 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 00:04:36 | Thaldena (Mahaweli Ganga) | 1.03 | 🟢 Normal | 2.812 | 🔺 Rising |
| 2027-01-01 18:02:45 | Weraganthota (Mahaweli Ganga) | -0.48 | 🟢 Normal | 0.198 | 🔺 Rising |
| 2027-01-01 23:07:26 | Putupaula (Kalu Ganga) | 0.52 | 🟢 Normal | 0.087 | 🔺 Rising |
| 2027-01-01 23:07:45 | Magura (Kalu Ganga) | 1.52 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2027-01-02 01:01:06 | Glencourse (Kelani Ganga) | 9.25 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2027-01-02 00:03:50 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.96 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2027-01-02 01:01:45 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2027-01-02 01:02:52 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 23:04:08 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2027-01-02 01:02:25 | Moragaswewa (Deduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 00:06:50 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-02 01:02:19 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-02 00:01:42 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2027-01-01 18:00:10 | Galgamuwa (Mee Oya) | 0.32 | 🟢 Normal | 0.000 |  |
| 2027-01-02 00:03:02 | Pitabeddara (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2027-01-02 00:23:23 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2027-01-02 00:04:46 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 00:08:31 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2027-01-02 00:12:33 | Moraketiya (Walawe Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2027-01-02 00:03:02 | Siyambalanduwa (Heda Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2027-01-02 01:02:10 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-02 00:02:27 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-02 00:06:31 | Holombuwa (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 00:09:50 | Urawa (Nilwala Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-01 23:01:49 | Kuda Oya (Kirindi Oya) | 1.46 | 🟢 Normal | 0.000 |  |
| 2027-01-02 00:43:54 | Thalgahagoda (Nilwala Ganga) | 0.38 | 🟢 Normal | -0.008 |  |
| 2027-01-02 00:07:46 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | -0.009 |  |
| 2027-01-02 01:01:25 | Ellagawa (Kalu Ganga) | 4.56 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:00:07 | Thanthirimale (Malwathu Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2027-01-02 01:01:09 | Padiyathalawa (Maduru Oya) | 1.25 | 🟢 Normal | -0.011 |  |
| 2027-01-01 23:01:05 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | -0.011 |  |
| 2027-01-01 23:24:01 | Panadugama (Nilwala Ganga) | 2.80 | 🟢 Normal | -0.016 |  |
| 2027-01-02 00:06:57 | Baddegama (Gin Ganga) | 1.36 | 🟢 Normal | -0.019 |  |
| 2027-01-02 00:05:24 | Rathnapura (Kalu Ganga) | 1.16 | 🟢 Normal | -0.019 |  |
| 2027-01-02 00:06:09 | Dunamale (Aththanagalu Oya) | 1.62 | 🟢 Normal | -0.019 |  |
| 2027-01-02 01:01:52 | Manampitiya (Mahaweli Ganga) | 2.57 | 🟢 Normal | -0.021 |  |
| 2027-01-02 00:04:12 | Hanwella (Kelani Ganga) | 0.64 | 🟢 Normal | -0.031 |  |
| 2027-01-02 01:00:49 | Thawalama (Gin Ganga) | 1.49 | 🟢 Normal | -0.032 |  |
| 2027-01-02 01:01:57 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | -0.051 |  |

## River Water Level Charts by Station

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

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

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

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

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)