# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_11:03:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **359,252 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 11:03:15 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:03:14 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.034 |  |
| 2027-01-02 11:03:08 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-02 11:02:51 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:02:24 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 11:02:22 | Baddegama (Gin Ganga) | 1.15 | 🟢 Normal | -0.020 |  |
| 2027-01-02 11:02:15 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 11:02:08 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2027-01-02 11:01:58 | Manampitiya (Mahaweli Ganga) | 2.28 | 🟢 Normal | -0.020 |  |
| 2027-01-02 11:01:53 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2027-01-02 11:01:52 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-02 11:01:50 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:01:48 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | -0.050 |  |
| 2027-01-02 11:01:45 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:01:32 | Badalgama (Maha Oya) | 2.16 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:01:27 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:01:26 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 11:01:20 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.154 | 🔺 Rising |
| 2027-01-02 11:01:14 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:00:55 | Moragaswewa (Deduru Oya) | 0.36 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:00:46 | Thalgahagoda (Nilwala Ganga) | 0.27 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:18:17 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 11:01:20 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.154 | 🔺 Rising |
| 2027-01-02 10:01:08 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2027-01-02 10:02:32 | Putupaula (Kalu Ganga) | 0.48 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-02 11:01:52 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-02 11:02:24 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 11:02:15 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 11:01:26 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:02:32 | Giriulla (Maha Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:05:13 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:05:16 | Glencourse (Kelani Ganga) | 8.98 | 🟢 Normal | 0.000 |  |
| 2027-01-02 11:03:08 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-02 11:01:53 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:04:29 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:04:37 | Rathnapura (Kalu Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:06:04 | Peradeniya (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:18:17 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 11:02:08 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:08:56 | Holombuwa (Kelani Ganga) | 0.30 | 🟢 Normal | -0.009 |  |
| 2027-01-02 10:06:35 | Panadugama (Nilwala Ganga) | 2.60 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:01:45 | Nakkala (Kumbukkan Oya) | 1.48 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:02:51 | Wellawaya (Kirindi Oya) | 1.29 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:03:48 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:03:15 | Siyambalanduwa (Heda Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:01:14 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:01:50 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:00:46 | Thalgahagoda (Nilwala Ganga) | 0.27 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:01:33 | Ellagawa (Kalu Ganga) | 4.50 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:01:27 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:01:32 | Badalgama (Maha Oya) | 2.16 | 🟢 Normal | -0.010 |  |
| 2027-01-02 11:00:55 | Moragaswewa (Deduru Oya) | 0.36 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:03:21 | Horowpothana (Yan Oya) | 2.45 | 🟢 Normal | -0.011 |  |
| 2027-01-02 11:01:58 | Manampitiya (Mahaweli Ganga) | 2.28 | 🟢 Normal | -0.020 |  |
| 2027-01-02 10:03:39 | Hanwella (Kelani Ganga) | 0.72 | 🟢 Normal | -0.020 |  |
| 2027-01-02 11:02:22 | Baddegama (Gin Ganga) | 1.15 | 🟢 Normal | -0.020 |  |
| 2027-01-02 10:07:21 | Pitabeddara (Nilwala Ganga) | 0.70 | 🟢 Normal | -0.021 |  |
| 2027-01-02 10:08:41 | Magura (Kalu Ganga) | 1.58 | 🟢 Normal | -0.029 |  |
| 2027-01-02 11:03:14 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.034 |  |
| 2027-01-02 11:01:48 | Thanamalwila (Kirindi Oya) | 1.25 | 🟢 Normal | -0.050 |  |
| 2027-01-02 10:02:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.18 | 🟢 Normal | -0.061 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)