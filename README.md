# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_13:03:11-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **359,329 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **16** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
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
| 2027-01-02 13:01:53 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:03:01 | Nawalapitiya (Mahaweli Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:01:48 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 12:01:17 | Giriulla (Maha Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2027-01-02 12:02:47 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2027-01-02 12:03:00 | Pitabeddara (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-02 12:12:07 | Panadugama (Nilwala Ganga) | 2.60 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:02:18 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2027-01-02 12:08:16 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2027-01-02 13:01:04 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2027-01-02 12:04:24 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 12:03:07 | Badalgama (Maha Oya) | 2.16 | 🟢 Normal | 0.000 |  |
| 2027-01-02 12:01:47 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2027-01-02 12:03:15 | Peradeniya (Mahaweli Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2027-01-02 12:11:40 | Thalgahagoda (Nilwala Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 12:08:56 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | -0.009 |  |
| 2027-01-02 12:06:23 | Deraniyagala (Kelani Ganga) | 0.39 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:01:00 | Siyambalanduwa (Heda Oya) | 1.13 | 🟢 Normal | -0.010 |  |
| 2027-01-02 12:02:11 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2027-01-02 12:04:16 | Hanwella (Kelani Ganga) | 0.69 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:01:45 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:01:12 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | -0.010 |  |
| 2027-01-02 12:06:50 | Horowpothana (Yan Oya) | 2.43 | 🟢 Normal | -0.010 |  |
| 2027-01-02 12:05:08 | Norwood (Kelani Ganga) | 0.67 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:01:08 | Manampitiya (Mahaweli Ganga) | 2.24 | 🟢 Normal | -0.010 |  |
| 2027-01-02 12:04:59 | Glencourse (Kelani Ganga) | 8.92 | 🟢 Normal | -0.010 |  |
| 2027-01-02 13:03:11 | Moragaswewa (Deduru Oya) | 0.35 | 🟢 Normal | -0.010 |  |
| 2027-01-02 12:01:19 | Ellagawa (Kalu Ganga) | 4.49 | 🟢 Normal | -0.011 |  |
| 2027-01-02 13:02:12 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | -0.011 |  |
| 2027-01-02 12:08:16 | Urawa (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.015 |  |
| 2027-01-02 13:00:28 | Baddegama (Gin Ganga) | 1.11 | 🟢 Normal | -0.021 |  |
| 2027-01-02 13:01:06 | Thanamalwila (Kirindi Oya) | 1.21 | 🟢 Normal | -0.021 |  |
| 2027-01-02 12:11:36 | Magura (Kalu Ganga) | 1.52 | 🟢 Normal | -0.028 |  |
| 2027-01-02 13:01:04 | Weraganthota (Mahaweli Ganga) | -1.01 | 🟢 Normal | -0.030 |  |
| 2027-01-02 12:06:27 | Thawalama (Gin Ganga) | 1.47 | 🟢 Normal | -0.037 |  |
| 2027-01-02 13:01:38 | Putupaula (Kalu Ganga) | 0.39 | 🟢 Normal | -0.051 |  |
| 2027-01-02 12:05:10 | Rathnapura (Kalu Ganga) | 1.01 | 🟢 Normal | -0.053 |  |
| 2027-01-02 12:05:22 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.059 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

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

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)