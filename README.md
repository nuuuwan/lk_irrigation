# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--02_08:29:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **359,153 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 08:29:51 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:13:11 | Horowpothana (Yan Oya) | 2.47 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:12:03 | Rathnapura (Kalu Ganga) | 1.09 | 🟢 Normal | -0.009 |  |
| 2027-01-02 08:09:55 | Magura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.029 |  |
| 2027-01-02 08:09:30 | Holombuwa (Kelani Ganga) | 0.32 | 🟢 Normal | -0.057 |  |
| 2027-01-02 08:08:34 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | -0.027 |  |
| 2027-01-02 08:08:33 | Panadugama (Nilwala Ganga) | 2.63 | 🟢 Normal | -0.022 |  |
| 2027-01-02 08:07:31 | Peradeniya (Mahaweli Ganga) | 1.69 | 🟢 Normal | -0.010 |  |
| 2027-01-02 08:07:21 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2027-01-02 08:06:07 | Baddegama (Gin Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:05:53 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:05:36 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | -0.005 |  |
| 2027-01-02 08:05:31 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:04:27 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:04:26 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | -0.010 |  |
| 2027-01-02 08:04:22 | Hanwella (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:03:54 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:03:39 | Pitabeddara (Nilwala Ganga) | 0.72 | 🟢 Normal | -0.019 |  |
| 2027-01-02 08:03:22 | Glencourse (Kelani Ganga) | 8.98 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:03:11 | Kithulgala (Kelani Ganga) | 1.53 | 🟢 Normal | -0.020 |  |
| 2027-01-02 08:03:05 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | -0.116 |  |
| 2027-01-02 08:03:04 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:03:02 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:03:02 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-02 08:03:01 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:02:37 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:02:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.32 | 🟢 Normal | -0.082 |  |
| 2027-01-02 08:02:08 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2027-01-02 08:02:00 | Giriulla (Maha Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:01:59 | Thalgahagoda (Nilwala Ganga) | 0.28 | 🟢 Normal | -0.041 |  |
| 2027-01-02 08:01:44 | Ellagawa (Kalu Ganga) | 4.52 | 🟢 Normal | -0.010 |  |
| 2027-01-02 08:01:41 | Manampitiya (Mahaweli Ganga) | 2.31 | 🟢 Normal | -0.021 |  |
| 2027-01-02 08:01:39 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:01:34 | Weraganthota (Mahaweli Ganga) | -0.91 | 🟢 Normal | -0.010 |  |
| 2027-01-02 08:01:17 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | -0.034 |  |
| 2027-01-02 08:01:10 | Moragaswewa (Deduru Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:00:58 | Thanthirimale (Malwathu Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:00:29 | Nakkala (Kumbukkan Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2027-01-02 07:51:29 | Thanthirimale (Malwathu Oya) | 1.09 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-02 08:03:02 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2027-01-02 08:07:21 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2027-01-02 08:03:54 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:00:29 | Nakkala (Kumbukkan Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:01:10 | Moragaswewa (Deduru Oya) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:01:39 | Nawalapitiya (Mahaweli Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:02:00 | Giriulla (Maha Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:13:11 | Horowpothana (Yan Oya) | 2.47 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:05:53 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:04:22 | Hanwella (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:06:07 | Baddegama (Gin Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:03:04 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:03:22 | Glencourse (Kelani Ganga) | 8.98 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:03:02 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:02:37 | Siyambalanduwa (Heda Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:03:01 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:04:27 | Katharagama (Menik Ganga) | 0.57 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:05:31 | Badalgama (Maha Oya) | 2.18 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:00:58 | Thanthirimale (Malwathu Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-02 08:29:51 | Urawa (Nilwala Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2027-01-02 06:00:24 | Galgamuwa (Mee Oya) | 0.30 | 🟢 Normal | -0.002 |  |
| 2027-01-02 08:05:36 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | -0.005 |  |
| 2027-01-02 08:12:03 | Rathnapura (Kalu Ganga) | 1.09 | 🟢 Normal | -0.009 |  |
| 2027-01-02 08:07:31 | Peradeniya (Mahaweli Ganga) | 1.69 | 🟢 Normal | -0.010 |  |
| 2027-01-02 08:02:08 | Kuda Oya (Kirindi Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2027-01-02 08:01:34 | Weraganthota (Mahaweli Ganga) | -0.91 | 🟢 Normal | -0.010 |  |
| 2027-01-02 08:01:44 | Ellagawa (Kalu Ganga) | 4.52 | 🟢 Normal | -0.010 |  |
| 2027-01-02 08:04:26 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | -0.010 |  |
| 2027-01-02 08:03:39 | Pitabeddara (Nilwala Ganga) | 0.72 | 🟢 Normal | -0.019 |  |
| 2027-01-02 08:03:11 | Kithulgala (Kelani Ganga) | 1.53 | 🟢 Normal | -0.020 |  |
| 2027-01-02 08:01:41 | Manampitiya (Mahaweli Ganga) | 2.31 | 🟢 Normal | -0.021 |  |
| 2027-01-02 08:08:33 | Panadugama (Nilwala Ganga) | 2.63 | 🟢 Normal | -0.022 |  |
| 2027-01-02 08:08:34 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | -0.027 |  |
| 2027-01-02 08:09:55 | Magura (Kalu Ganga) | 1.65 | 🟢 Normal | -0.029 |  |
| 2027-01-02 08:01:17 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | -0.034 |  |
| 2027-01-02 08:01:59 | Thalgahagoda (Nilwala Ganga) | 0.28 | 🟢 Normal | -0.041 |  |
| 2027-01-02 08:09:30 | Holombuwa (Kelani Ganga) | 0.32 | 🟢 Normal | -0.057 |  |
| 2027-01-02 08:02:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.32 | 🟢 Normal | -0.082 |  |
| 2027-01-02 08:03:05 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | -0.116 |  |

## River Water Level Charts by Station

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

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

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)