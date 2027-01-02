# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_20:02:27-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **359,603 measurements** from **39** stations.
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
| 2027-01-02 20:02:27 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 20:02:26 | Nakkala (Kumbukkan Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2027-01-02 20:02:20 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | -0.020 |  |
| 2027-01-02 20:02:11 | Padiyathalawa (Maduru Oya) | 1.06 | 🟢 Normal | -0.031 |  |
| 2027-01-02 20:01:59 | Glencourse (Kelani Ganga) | 8.78 | 🟢 Normal | -0.030 |  |
| 2027-01-02 20:01:55 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | -0.010 |  |
| 2027-01-02 20:01:38 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2027-01-02 20:01:37 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 20:01:37 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2027-01-02 20:01:33 | Ellagawa (Kalu Ganga) | 4.44 | 🟢 Normal | -0.010 |  |
| 2027-01-02 20:01:16 | Moragaswewa (Deduru Oya) | 0.35 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2027-01-02 20:01:12 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2027-01-02 20:00:41 | Magura (Kalu Ganga) | 1.39 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 18:00:56 | Weraganthota (Mahaweli Ganga) | -0.82 | 🟢 Normal | 0.188 | 🔺 Rising |
| 2027-01-02 19:05:16 | Kithulgala (Kelani Ganga) | 1.95 | 🟢 Normal | 0.112 | 🔺 Rising |
| 2027-01-02 19:07:08 | Peradeniya (Mahaweli Ganga) | 1.66 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2027-01-02 19:03:28 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2027-01-02 20:01:16 | Moragaswewa (Deduru Oya) | 0.35 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2027-01-02 19:12:29 | Thawalama (Gin Ganga) | 1.44 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2027-01-02 19:12:15 | Putupaula (Kalu Ganga) | 0.37 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2027-01-02 19:04:26 | Thalgahagoda (Nilwala Ganga) | 0.25 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 18:01:08 | Thanthirimale (Malwathu Oya) | 1.13 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-02 20:01:12 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:01:49 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2027-01-02 20:01:37 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:11:52 | Giriulla (Maha Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2027-01-02 18:04:41 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:02:53 | Hanwella (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2027-01-02 20:02:27 | Deraniyagala (Kelani Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:07:49 | Panadugama (Nilwala Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:04:48 | Moraketiya (Walawe Ganga) | 0.99 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:04:53 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:07:03 | Badalgama (Maha Oya) | 2.15 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:10:01 | Holombuwa (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:05:10 | Rathnapura (Kalu Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:10:34 | Urawa (Nilwala Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2027-01-02 20:01:38 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:08:04 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 19:20:23 | Pitabeddara (Nilwala Ganga) | 0.69 | 🟢 Normal | -0.008 |  |
| 2027-01-02 19:11:48 | Manampitiya (Mahaweli Ganga) | 2.16 | 🟢 Normal | -0.009 |  |
| 2027-01-02 19:07:24 | Thaldena (Mahaweli Ganga) | 0.93 | 🟢 Normal | -0.009 |  |
| 2027-01-02 20:02:26 | Nakkala (Kumbukkan Oya) | 1.39 | 🟢 Normal | -0.010 |  |
| 2027-01-02 20:01:55 | Horowpothana (Yan Oya) | 2.35 | 🟢 Normal | -0.010 |  |
| 2027-01-02 20:01:33 | Ellagawa (Kalu Ganga) | 4.44 | 🟢 Normal | -0.010 |  |
| 2027-01-02 19:03:22 | Norwood (Kelani Ganga) | 0.65 | 🟢 Normal | -0.010 |  |
| 2027-01-02 20:00:41 | Magura (Kalu Ganga) | 1.39 | 🟢 Normal | -0.010 |  |
| 2027-01-02 20:01:37 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2027-01-02 20:02:20 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | -0.020 |  |
| 2027-01-02 20:01:59 | Glencourse (Kelani Ganga) | 8.78 | 🟢 Normal | -0.030 |  |
| 2027-01-02 18:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.01 | 🟢 Normal | -0.031 |  |
| 2027-01-02 20:02:11 | Padiyathalawa (Maduru Oya) | 1.06 | 🟢 Normal | -0.031 |  |
| 2027-01-02 19:03:12 | Dunamale (Aththanagalu Oya) | 0.91 | 🟢 Normal | -0.040 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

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

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)