# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_10:18:17-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **359,231 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 10:18:17 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:10:08 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.041 |  |
| 2027-01-02 10:08:56 | Holombuwa (Kelani Ganga) | 0.30 | 🟢 Normal | -0.009 |  |
| 2027-01-02 10:08:41 | Magura (Kalu Ganga) | 1.58 | 🟢 Normal | -0.029 |  |
| 2027-01-02 10:07:21 | Pitabeddara (Nilwala Ganga) | 0.70 | 🟢 Normal | -0.021 |  |
| 2027-01-02 10:07:21 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:06:35 | Panadugama (Nilwala Ganga) | 2.60 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:06:04 | Peradeniya (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:05:36 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:05:16 | Glencourse (Kelani Ganga) | 8.98 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:04:37 | Rathnapura (Kalu Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:04:29 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:04:10 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:03:48 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:03:47 | Baddegama (Gin Ganga) | 1.17 | 🟢 Normal | -0.020 |  |
| 2027-01-02 10:03:39 | Hanwella (Kelani Ganga) | 0.72 | 🟢 Normal | -0.020 |  |
| 2027-01-02 10:03:23 | Badalgama (Maha Oya) | 2.17 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:03:21 | Horowpothana (Yan Oya) | 2.45 | 🟢 Normal | -0.011 |  |
| 2027-01-02 10:03:17 | Moragaswewa (Deduru Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:02:56 | Kithulgala (Kelani Ganga) | 1.28 | 🟢 Normal | -0.269 |  |
| 2027-01-02 10:02:43 | Galgamuwa (Mee Oya) | 0.30 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:02:36 | Siyambalanduwa (Heda Oya) | 1.15 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:02:32 | Giriulla (Maha Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:02:32 | Putupaula (Kalu Ganga) | 0.48 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-02 10:02:18 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:02:18 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:02:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.18 | 🟢 Normal | -0.061 |  |
| 2027-01-02 10:02:11 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:02:02 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | -0.033 |  |
| 2027-01-02 10:01:44 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:01:41 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:01:33 | Ellagawa (Kalu Ganga) | 4.50 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:01:32 | Thanthirimale (Malwathu Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:01:21 | Thalgahagoda (Nilwala Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:01:08 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2027-01-02 10:01:07 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.051 |  |
| 2027-01-02 10:00:55 | Manampitiya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.011 |  |
| 2027-01-02 10:00:36 | Nakkala (Kumbukkan Oya) | 1.49 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 10:01:08 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2027-01-02 10:02:32 | Putupaula (Kalu Ganga) | 0.48 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-02 10:01:44 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:03:17 | Moragaswewa (Deduru Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:01:41 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:02:11 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:02:32 | Giriulla (Maha Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:02:43 | Galgamuwa (Mee Oya) | 0.30 | 🟢 Normal | 0.000 |  |
| 2027-01-02 09:05:13 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:02:18 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:05:16 | Glencourse (Kelani Ganga) | 8.98 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:07:21 | Dunamale (Aththanagalu Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:04:29 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:03:23 | Badalgama (Maha Oya) | 2.17 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:04:37 | Rathnapura (Kalu Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:01:32 | Thanthirimale (Malwathu Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:06:04 | Peradeniya (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:18:17 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:01:21 | Thalgahagoda (Nilwala Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:05:36 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2027-01-02 10:08:56 | Holombuwa (Kelani Ganga) | 0.30 | 🟢 Normal | -0.009 |  |
| 2027-01-02 10:06:35 | Panadugama (Nilwala Ganga) | 2.60 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:03:48 | Deraniyagala (Kelani Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:02:18 | Moraketiya (Walawe Ganga) | 1.01 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:02:36 | Siyambalanduwa (Heda Oya) | 1.15 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:00:36 | Nakkala (Kumbukkan Oya) | 1.49 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:01:33 | Ellagawa (Kalu Ganga) | 4.50 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:04:10 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | -0.010 |  |
| 2027-01-02 10:00:55 | Manampitiya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.011 |  |
| 2027-01-02 10:03:21 | Horowpothana (Yan Oya) | 2.45 | 🟢 Normal | -0.011 |  |
| 2027-01-02 10:03:47 | Baddegama (Gin Ganga) | 1.17 | 🟢 Normal | -0.020 |  |
| 2027-01-02 10:03:39 | Hanwella (Kelani Ganga) | 0.72 | 🟢 Normal | -0.020 |  |
| 2027-01-02 10:07:21 | Pitabeddara (Nilwala Ganga) | 0.70 | 🟢 Normal | -0.021 |  |
| 2027-01-02 10:08:41 | Magura (Kalu Ganga) | 1.58 | 🟢 Normal | -0.029 |  |
| 2027-01-02 10:02:02 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | -0.033 |  |
| 2027-01-02 10:10:08 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.041 |  |
| 2027-01-02 10:01:07 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.051 |  |
| 2027-01-02 10:02:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.18 | 🟢 Normal | -0.061 |  |
| 2027-01-02 10:02:56 | Kithulgala (Kelani Ganga) | 1.28 | 🟢 Normal | -0.269 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)