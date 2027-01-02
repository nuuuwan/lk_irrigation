# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_09:20:20-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **359,193 measurements** from **39** stations.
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
| 2027-01-02 09:20:20 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:11:28 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:11:12 | Pitabeddara (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:07:56 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.018 |  |
| 2027-01-02 09:07:33 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | -0.011 |  |
| 2027-01-02 09:07:26 | Rathnapura (Kalu Ganga) | 1.08 | 🟢 Normal | -0.011 |  |
| 2027-01-02 09:06:55 | Magura (Kalu Ganga) | 1.61 | 🟢 Normal | -0.042 |  |
| 2027-01-02 09:06:39 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | -0.019 |  |
| 2027-01-02 09:06:29 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 09:06:22 | Thalgahagoda (Nilwala Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:06:22 | Galgamuwa (Mee Oya) | 0.30 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:06:20 | Galgamuwa (Mee Oya) | 0.30 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:06:07 | Peradeniya (Mahaweli Ganga) | 1.65 | 🟢 Normal | -0.041 |  |
| 2027-01-02 09:05:13 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:04:53 | Glencourse (Kelani Ganga) | 8.98 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:04:44 | Panadugama (Nilwala Ganga) | 2.61 | 🟢 Normal | -0.021 |  |
| 2027-01-02 09:04:44 | Manampitiya (Mahaweli Ganga) | 2.31 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:04:22 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:04:13 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:03:55 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2027-01-02 09:03:25 | Giriulla (Maha Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:03:14 | Holombuwa (Kelani Ganga) | 0.31 | 🟢 Normal | -0.011 |  |
| 2027-01-02 09:03:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | -0.079 |  |
| 2027-01-02 09:02:58 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:02:49 | Kithulgala (Kelani Ganga) | 1.55 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-02 09:02:49 | Hanwella (Kelani Ganga) | 0.74 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:02:46 | Ellagawa (Kalu Ganga) | 4.51 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:02:41 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:02:41 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:02:30 | Moragaswewa (Deduru Oya) | 0.37 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:02:18 | Baddegama (Gin Ganga) | 1.19 | 🟢 Normal | -0.021 |  |
| 2027-01-02 09:02:14 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:02:10 | Badalgama (Maha Oya) | 2.17 | 🟢 Normal | -0.011 |  |
| 2027-01-02 09:02:07 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2027-01-02 09:02:03 | Thanthirimale (Malwathu Oya) | 1.08 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:01:45 | Nakkala (Kumbukkan Oya) | 1.50 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:01:37 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:01:23 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:01:14 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:01:03 | Weraganthota (Mahaweli Ganga) | -0.70 | 🟢 Normal | 0.212 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 09:01:03 | Weraganthota (Mahaweli Ganga) | -0.70 | 🟢 Normal | 0.212 | 🔺 Rising |
| 2027-01-02 09:02:07 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2027-01-02 09:02:49 | Kithulgala (Kelani Ganga) | 1.55 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-02 09:03:55 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | 0.015 | 🔺 Rising |
| 2027-01-02 09:06:29 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 09:01:14 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:01:23 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:03:25 | Giriulla (Maha Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:06:22 | Galgamuwa (Mee Oya) | 0.30 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:11:12 | Pitabeddara (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:05:13 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:02:58 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:04:53 | Glencourse (Kelani Ganga) | 8.98 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:01:37 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:02:41 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:04:13 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:04:44 | Manampitiya (Mahaweli Ganga) | 2.31 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:20:20 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:06:22 | Thalgahagoda (Nilwala Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:02:14 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:11:28 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:02:30 | Moragaswewa (Deduru Oya) | 0.37 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:01:45 | Nakkala (Kumbukkan Oya) | 1.50 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:02:03 | Thanthirimale (Malwathu Oya) | 1.08 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:02:46 | Ellagawa (Kalu Ganga) | 4.51 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:02:41 | Siyambalanduwa (Heda Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:04:22 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:02:49 | Hanwella (Kelani Ganga) | 0.74 | 🟢 Normal | -0.010 |  |
| 2027-01-02 09:02:10 | Badalgama (Maha Oya) | 2.17 | 🟢 Normal | -0.011 |  |
| 2027-01-02 09:07:26 | Rathnapura (Kalu Ganga) | 1.08 | 🟢 Normal | -0.011 |  |
| 2027-01-02 09:07:33 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | -0.011 |  |
| 2027-01-02 09:03:14 | Holombuwa (Kelani Ganga) | 0.31 | 🟢 Normal | -0.011 |  |
| 2027-01-02 09:07:56 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | -0.018 |  |
| 2027-01-02 09:06:39 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | -0.019 |  |
| 2027-01-02 09:02:18 | Baddegama (Gin Ganga) | 1.19 | 🟢 Normal | -0.021 |  |
| 2027-01-02 09:04:44 | Panadugama (Nilwala Ganga) | 2.61 | 🟢 Normal | -0.021 |  |
| 2027-01-02 09:06:07 | Peradeniya (Mahaweli Ganga) | 1.65 | 🟢 Normal | -0.041 |  |
| 2027-01-02 09:06:55 | Magura (Kalu Ganga) | 1.61 | 🟢 Normal | -0.042 |  |
| 2027-01-02 09:03:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.24 | 🟢 Normal | -0.079 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)