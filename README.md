# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_06:11:26-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **359,078 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **43** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 06:11:26 | Panadugama (Nilwala Ganga) | 2.67 | 🟢 Normal | -0.025 |  |
| 2027-01-02 06:09:21 | Thalgahagoda (Nilwala Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:09:11 | Moragaswewa (Deduru Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:08:34 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:08:29 | Hanwella (Kelani Ganga) | 0.70 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2027-01-02 06:08:02 | Peradeniya (Mahaweli Ganga) | 1.70 | 🟢 Normal | -0.059 |  |
| 2027-01-02 06:07:58 | Baddegama (Gin Ganga) | 1.22 | 🟢 Normal | -108.000 |  |
| 2027-01-02 06:07:57 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | -108.000 |  |
| 2027-01-02 06:07:16 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:07:16 | Holombuwa (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:06:42 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.026 |  |
| 2027-01-02 06:06:37 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:06:08 | Weraganthota (Mahaweli Ganga) | -0.70 | 🟢 Normal | -0.018 |  |
| 2027-01-02 06:06:04 | Pitabeddara (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:05:54 | Norwood (Kelani Ganga) | 0.64 | 🟢 Normal | -0.010 |  |
| 2027-01-02 06:05:47 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:05:42 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:05:39 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | -0.092 |  |
| 2027-01-02 06:05:35 | Katharagama (Menik Ganga) | 0.50 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2027-01-02 06:04:53 | Giriulla (Maha Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2027-01-02 06:04:51 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2027-01-02 06:04:40 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:04:18 | Moragaswewa (Deduru Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:04:01 | Ellagawa (Kalu Ganga) | 4.55 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:03:55 | Thalgahagoda (Nilwala Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:03:55 | Nakkala (Kumbukkan Oya) | 1.52 | 🟢 Normal | -0.010 |  |
| 2027-01-02 06:03:35 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:03:05 | Dunamale (Aththanagalu Oya) | 1.42 | 🟢 Normal | -0.067 |  |
| 2027-01-02 06:02:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.39 | 🟢 Normal | 0.198 | 🔺 Rising |
| 2027-01-02 06:02:40 | Rathnapura (Kalu Ganga) | 1.10 | 🟢 Normal | -0.011 |  |
| 2027-01-02 06:02:27 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:01:56 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | -0.010 |  |
| 2027-01-02 06:01:51 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2027-01-02 06:01:46 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:01:43 | Padiyathalawa (Maduru Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2027-01-02 06:01:36 | Putupaula (Kalu Ganga) | 0.53 | 🟢 Normal | -0.077 |  |
| 2027-01-02 06:01:35 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:01:08 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:01:02 | Manampitiya (Mahaweli Ganga) | 2.36 | 🟢 Normal | -0.031 |  |
| 2027-01-02 06:00:27 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2027-01-02 06:00:24 | Galgamuwa (Mee Oya) | 0.30 | 🟢 Normal | -0.002 |  |
| 2027-01-02 06:00:24 | Thawalama (Gin Ganga) | 1.48 | 🟢 Normal | 0.000 |  |
| 2027-01-02 05:47:43 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.34 | 🟢 Normal | 0.198 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 06:02:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.39 | 🟢 Normal | 0.198 | 🔺 Rising |
| 2027-01-02 06:05:35 | Katharagama (Menik Ganga) | 0.50 | 🟢 Normal | 0.117 | 🔺 Rising |
| 2027-01-02 06:00:27 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2027-01-02 06:08:29 | Hanwella (Kelani Ganga) | 0.70 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2027-01-02 06:01:51 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2027-01-02 06:01:08 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:09:11 | Moragaswewa (Deduru Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:05:47 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:07:16 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:06:37 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:06:04 | Pitabeddara (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:04:01 | Ellagawa (Kalu Ganga) | 4.55 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:03:35 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:02:27 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:01:35 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:01:46 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:07:16 | Holombuwa (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:00:24 | Thawalama (Gin Ganga) | 1.48 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:08:34 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:09:21 | Thalgahagoda (Nilwala Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:05:42 | Thanamalwila (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:00:24 | Galgamuwa (Mee Oya) | 0.30 | 🟢 Normal | -0.002 |  |
| 2027-01-02 06:03:55 | Nakkala (Kumbukkan Oya) | 1.52 | 🟢 Normal | -0.010 |  |
| 2027-01-02 06:01:56 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | -0.010 |  |
| 2027-01-02 06:04:53 | Giriulla (Maha Oya) | 1.07 | 🟢 Normal | -0.010 |  |
| 2027-01-02 06:05:54 | Norwood (Kelani Ganga) | 0.64 | 🟢 Normal | -0.010 |  |
| 2027-01-02 06:01:43 | Padiyathalawa (Maduru Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2027-01-01 18:00:07 | Thanthirimale (Malwathu Oya) | 1.19 | 🟢 Normal | -0.010 |  |
| 2027-01-02 06:04:51 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2027-01-02 06:02:40 | Rathnapura (Kalu Ganga) | 1.10 | 🟢 Normal | -0.011 |  |
| 2027-01-02 06:06:08 | Weraganthota (Mahaweli Ganga) | -0.70 | 🟢 Normal | -0.018 |  |
| 2027-01-02 06:11:26 | Panadugama (Nilwala Ganga) | 2.67 | 🟢 Normal | -0.025 |  |
| 2027-01-02 06:06:42 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.026 |  |
| 2027-01-02 06:01:02 | Manampitiya (Mahaweli Ganga) | 2.36 | 🟢 Normal | -0.031 |  |
| 2027-01-02 06:08:02 | Peradeniya (Mahaweli Ganga) | 1.70 | 🟢 Normal | -0.059 |  |
| 2027-01-02 06:03:05 | Dunamale (Aththanagalu Oya) | 1.42 | 🟢 Normal | -0.067 |  |
| 2027-01-02 06:01:36 | Putupaula (Kalu Ganga) | 0.53 | 🟢 Normal | -0.077 |  |
| 2027-01-02 06:05:39 | Glencourse (Kelani Ganga) | 9.10 | 🟢 Normal | -0.092 |  |
| 2027-01-02 06:07:58 | Baddegama (Gin Ganga) | 1.22 | 🟢 Normal | -108.000 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)