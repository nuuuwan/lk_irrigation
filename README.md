# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_13:17:37-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **359,354 measurements** from **39** stations.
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
| 2027-01-02 13:17:37 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:15:45 | Thawalama (Gin Ganga) | 1.44 | 🟢 Normal | -0.026 |  |
| 2027-01-02 13:14:53 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:12:39 | Rathnapura (Kalu Ganga) | 0.94 | 🟢 Normal | -0.062 |  |
| 2027-01-02 13:12:38 | Magura (Kalu Ganga) | 1.49 | 🟢 Normal | -0.029 |  |
| 2027-01-02 13:10:50 | Badalgama (Maha Oya) | 2.16 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:10:16 | Badalgama (Maha Oya) | 2.16 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:10:06 | Dunamale (Aththanagalu Oya) | 1.28 | 🟢 Normal | -0.019 |  |
| 2027-01-02 13:10:04 | Giriulla (Maha Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:08:31 | Deraniyagala (Kelani Ganga) | 0.39 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:06:59 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | -0.030 |  |
| 2027-01-02 13:06:56 | Thalgahagoda (Nilwala Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:06:36 | Glencourse (Kelani Ganga) | 8.91 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:06:01 | Peradeniya (Mahaweli Ganga) | 1.59 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:05:43 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:05:39 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:05:37 | Ellagawa (Kalu Ganga) | 4.49 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:05:04 | Thalgahagoda (Nilwala Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:04:56 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | -0.021 |  |
| 2027-01-02 13:03:51 | Urawa (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:03:45 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:03:44 | Thanthirimale (Malwathu Oya) | 1.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 13:03:30 | Hanwella (Kelani Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:03:29 | Panadugama (Nilwala Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:03:25 | Pitabeddara (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:03:11 | Moragaswewa (Deduru Oya) | 0.35 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:03:01 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:02:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 13:02:18 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:02:12 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | -0.011 |  |
| 2027-01-02 13:01:53 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:01:48 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:01:45 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:01:38 | Putupaula (Kalu Ganga) | 0.39 | 🟢 Normal | -0.051 |  |
| 2027-01-02 13:01:12 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:01:08 | Manampitiya (Mahaweli Ganga) | 2.24 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:01:06 | Thanamalwila (Kirindi Oya) | 1.21 | 🟢 Normal | -0.021 |  |
| 2027-01-02 13:01:04 | Weraganthota (Mahaweli Ganga) | -1.01 | 🟢 Normal | -0.030 |  |
| 2027-01-02 13:01:04 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:01:00 | Siyambalanduwa (Heda Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:00:28 | Baddegama (Gin Ganga) | 1.11 | 🟢 Normal | -0.021 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 13:02:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.17 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 13:03:44 | Thanthirimale (Malwathu Oya) | 1.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 13:01:53 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:03:01 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:01:48 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:10:04 | Giriulla (Maha Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:14:53 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:03:25 | Pitabeddara (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:05:39 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:08:31 | Deraniyagala (Kelani Ganga) | 0.39 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:05:37 | Ellagawa (Kalu Ganga) | 4.49 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:03:29 | Panadugama (Nilwala Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:05:43 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:02:18 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:01:04 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:03:45 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:10:50 | Badalgama (Maha Oya) | 2.16 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:03:51 | Urawa (Nilwala Ganga) | 0.55 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:06:56 | Thalgahagoda (Nilwala Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:17:37 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:06:01 | Peradeniya (Mahaweli Ganga) | 1.59 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:06:36 | Glencourse (Kelani Ganga) | 8.91 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:01:00 | Siyambalanduwa (Heda Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:01:45 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:01:12 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:03:30 | Hanwella (Kelani Ganga) | 0.68 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:01:08 | Manampitiya (Mahaweli Ganga) | 2.24 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:03:11 | Moragaswewa (Deduru Oya) | 0.35 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:02:12 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | -0.011 |  |
| 2027-01-02 13:10:06 | Dunamale (Aththanagalu Oya) | 1.28 | 🟢 Normal | -0.019 |  |
| 2027-01-02 13:00:28 | Baddegama (Gin Ganga) | 1.11 | 🟢 Normal | -0.021 |  |
| 2027-01-02 13:04:56 | Horowpothana (Yan Oya) | 2.41 | 🟢 Normal | -0.021 |  |
| 2027-01-02 13:01:06 | Thanamalwila (Kirindi Oya) | 1.21 | 🟢 Normal | -0.021 |  |
| 2027-01-02 13:15:45 | Thawalama (Gin Ganga) | 1.44 | 🟢 Normal | -0.026 |  |
| 2027-01-02 13:12:38 | Magura (Kalu Ganga) | 1.49 | 🟢 Normal | -0.029 |  |
| 2027-01-02 13:01:04 | Weraganthota (Mahaweli Ganga) | -1.01 | 🟢 Normal | -0.030 |  |
| 2027-01-02 13:06:59 | Nagalagam Street (Kelani Ganga) | 0.18 | 🟢 Normal | -0.030 |  |
| 2027-01-02 13:01:38 | Putupaula (Kalu Ganga) | 0.39 | 🟢 Normal | -0.051 |  |
| 2027-01-02 13:12:39 | Rathnapura (Kalu Ganga) | 0.94 | 🟢 Normal | -0.062 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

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

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)