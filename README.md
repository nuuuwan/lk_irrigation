# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--03_00:23:08-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **359,765 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-03 00:23:08 | Thalgahagoda (Nilwala Ganga) | 0.38 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2027-01-03 00:15:48 | Panadugama (Nilwala Ganga) | 2.59 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:15:33 | Panadugama (Nilwala Ganga) | 2.59 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:12:34 | Pitabeddara (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:10:13 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.061 |  |
| 2027-01-03 00:09:33 | Rathnapura (Kalu Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2027-01-03 00:07:35 | Kuda Oya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:07:23 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2027-01-03 00:07:15 | Baddegama (Gin Ganga) | 0.99 | 🟢 Normal | -0.009 |  |
| 2027-01-03 00:07:12 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2027-01-03 00:07:06 | Hanwella (Kelani Ganga) | 0.57 | 🟢 Normal | -0.009 |  |
| 2027-01-03 00:06:36 | Moraketiya (Walawe Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:06:14 | Giriulla (Maha Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:06:04 | Holombuwa (Kelani Ganga) | 0.36 | 🟢 Normal | -0.042 |  |
| 2027-01-03 00:04:51 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:04:01 | Dunamale (Aththanagalu Oya) | 0.81 | 🟢 Normal | -0.013 |  |
| 2027-01-03 00:03:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.92 | 🟢 Normal | -0.035 |  |
| 2027-01-03 00:03:35 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | -0.010 |  |
| 2027-01-03 00:03:22 | Norwood (Kelani Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:03:10 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:03:06 | Thaldena (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:03:00 | Badalgama (Maha Oya) | 2.14 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:02:20 | Siyambalanduwa (Heda Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:02:16 | Nakkala (Kumbukkan Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:02:12 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.030 |  |
| 2027-01-03 00:02:09 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:02:01 | Moragaswewa (Deduru Oya) | 0.50 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2027-01-03 00:02:00 | Manampitiya (Mahaweli Ganga) | 2.09 | 🟢 Normal | -0.020 |  |
| 2027-01-03 00:01:40 | Padiyathalawa (Maduru Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:01:16 | Ellagawa (Kalu Ganga) | 4.45 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:01:01 | Glencourse (Kelani Ganga) | 8.73 | 🟢 Normal | -0.010 |  |
| 2027-01-03 00:00:34 | Magura (Kalu Ganga) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:00:18 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 18:00:56 | Weraganthota (Mahaweli Ganga) | -0.82 | 🟢 Normal | 0.188 | 🔺 Rising |
| 2027-01-02 22:04:45 | Putupaula (Kalu Ganga) | 0.51 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2027-01-03 00:07:12 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2027-01-03 00:23:08 | Thalgahagoda (Nilwala Ganga) | 0.38 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2027-01-03 00:02:01 | Moragaswewa (Deduru Oya) | 0.50 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2027-01-02 18:01:08 | Thanthirimale (Malwathu Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-03 00:00:18 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:02:16 | Nakkala (Kumbukkan Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:02:09 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-02 23:01:35 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:06:14 | Giriulla (Maha Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2027-01-02 18:04:41 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:00:34 | Magura (Kalu Ganga) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:12:34 | Pitabeddara (Nilwala Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:03:22 | Norwood (Kelani Ganga) | 0.65 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:03:10 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:01:16 | Ellagawa (Kalu Ganga) | 4.45 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:15:48 | Panadugama (Nilwala Ganga) | 2.59 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:01:40 | Padiyathalawa (Maduru Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:06:36 | Moraketiya (Walawe Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:02:20 | Siyambalanduwa (Heda Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:03:06 | Thaldena (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:04:51 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:03:00 | Badalgama (Maha Oya) | 2.14 | 🟢 Normal | 0.000 |  |
| 2027-01-02 23:07:30 | Urawa (Nilwala Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:07:35 | Kuda Oya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-03 00:07:15 | Baddegama (Gin Ganga) | 0.99 | 🟢 Normal | -0.009 |  |
| 2027-01-03 00:07:06 | Hanwella (Kelani Ganga) | 0.57 | 🟢 Normal | -0.009 |  |
| 2027-01-03 00:09:33 | Rathnapura (Kalu Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2027-01-03 00:01:01 | Glencourse (Kelani Ganga) | 8.73 | 🟢 Normal | -0.010 |  |
| 2027-01-03 00:07:23 | Thanamalwila (Kirindi Oya) | 1.24 | 🟢 Normal | -0.010 |  |
| 2027-01-02 23:01:48 | Horowpothana (Yan Oya) | 2.34 | 🟢 Normal | -0.010 |  |
| 2027-01-03 00:03:35 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | -0.010 |  |
| 2027-01-03 00:04:01 | Dunamale (Aththanagalu Oya) | 0.81 | 🟢 Normal | -0.013 |  |
| 2027-01-03 00:02:00 | Manampitiya (Mahaweli Ganga) | 2.09 | 🟢 Normal | -0.020 |  |
| 2027-01-03 00:02:12 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.030 |  |
| 2027-01-03 00:03:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.92 | 🟢 Normal | -0.035 |  |
| 2027-01-03 00:06:04 | Holombuwa (Kelani Ganga) | 0.36 | 🟢 Normal | -0.042 |  |
| 2027-01-03 00:10:13 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.061 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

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

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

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

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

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

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)