# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_16:02:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,556 measurements** from **39** stations.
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
| 2027-01-01 16:02:59 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:59 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:54 | Dunamale (Aththanagalu Oya) | 1.81 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:42 | Manampitiya (Mahaweli Ganga) | 2.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2027-01-01 16:02:36 | Putupaula (Kalu Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:26 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.060 |  |
| 2027-01-01 16:02:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.03 | 🟢 Normal | -0.030 |  |
| 2027-01-01 16:02:17 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:11 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:09 | Weraganthota (Mahaweli Ganga) | -0.58 | 🟢 Normal | -0.219 |  |
| 2027-01-01 16:02:06 | Padiyathalawa (Maduru Oya) | 1.46 | 🟢 Normal | -0.011 |  |
| 2027-01-01 16:01:53 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.021 |  |
| 2027-01-01 16:01:50 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | -0.010 |  |
| 2027-01-01 16:01:46 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:00:15 | Thalgahagoda (Nilwala Ganga) | 0.30 | 🟢 Normal | -0.011 |  |
| 2027-01-01 16:00:12 | Nakkala (Kumbukkan Oya) | 1.72 | 🟢 Normal | -0.040 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 15:14:46 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2027-01-01 16:02:42 | Manampitiya (Mahaweli Ganga) | 2.62 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2027-01-01 15:17:36 | Rathnapura (Kalu Ganga) | 1.12 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2027-01-01 15:13:01 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:59 | Nawalapitiya (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:03:30 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:03:19 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:01:46 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:11:20 | Galgamuwa (Mee Oya) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:05:29 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:06:31 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:02:28 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:17 | Moraketiya (Walawe Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:54 | Dunamale (Aththanagalu Oya) | 1.81 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:59 | Katharagama (Menik Ganga) | 0.33 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:36 | Putupaula (Kalu Ganga) | 0.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:02:59 | Badalgama (Maha Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:06:38 | Holombuwa (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:15:33 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 16:02:11 | Kuda Oya (Kirindi Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2027-01-01 15:05:26 | Siyambalanduwa (Heda Oya) | 1.28 | 🟢 Normal | -0.010 |  |
| 2027-01-01 16:01:50 | Magura (Kalu Ganga) | 1.44 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:01:44 | Thanthirimale (Malwathu Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:04:12 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:02:35 | Ellagawa (Kalu Ganga) | 4.64 | 🟢 Normal | -0.010 |  |
| 2027-01-01 15:01:58 | Moragaswewa (Deduru Oya) | 0.45 | 🟢 Normal | -0.010 |  |
| 2027-01-01 16:02:06 | Padiyathalawa (Maduru Oya) | 1.46 | 🟢 Normal | -0.011 |  |
| 2027-01-01 15:01:26 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | -0.011 |  |
| 2027-01-01 16:00:15 | Thalgahagoda (Nilwala Ganga) | 0.30 | 🟢 Normal | -0.011 |  |
| 2027-01-01 15:04:23 | Hanwella (Kelani Ganga) | 0.77 | 🟢 Normal | -0.019 |  |
| 2027-01-01 16:01:53 | Thaldena (Mahaweli Ganga) | 1.12 | 🟢 Normal | -0.021 |  |
| 2027-01-01 15:01:13 | Peradeniya (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.021 |  |
| 2027-01-01 15:13:19 | Panadugama (Nilwala Ganga) | 2.91 | 🟢 Normal | -0.029 |  |
| 2027-01-01 16:02:20 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.03 | 🟢 Normal | -0.030 |  |
| 2027-01-01 16:00:12 | Nakkala (Kumbukkan Oya) | 1.72 | 🟢 Normal | -0.040 |  |
| 2027-01-01 16:02:26 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.060 |  |
| 2027-01-01 15:02:18 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | -0.072 |  |
| 2027-01-01 16:02:09 | Weraganthota (Mahaweli Ganga) | -0.58 | 🟢 Normal | -0.219 |  |
| 2027-01-01 15:11:59 | Baddegama (Gin Ganga) | 1.66 | 🟢 Normal | -0.344 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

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

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)