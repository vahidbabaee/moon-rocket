# ROCKET: MOON & PLANETS

> **Play / اجرا:** Open [`moon_rocket_v1.html`](moon_rocket_v1.html) in a modern browser (WebGL supported). No installation, server, or internet connection is required.  
> فایل [`moon_rocket_v1.html`](moon_rocket_v1.html) را در مرورگر مدرن باز کنید (با پشتیبانی WebGL). نیازی به نصب، سرور یا اینترنت نیست.

## V2 — ADVANCED SPACE EXPLORATION
### Open-World Rocket Building & Spaceflight Simulator

# ENGLISH VERSION

## 1. Main Development Vision

Transform the existing ROCKET: MOON & PLANETS game into a complete 3D spaceflight and rocket engineering simulator.

The player must be able to design rockets, assemble components, launch spacecraft, control their flight, reach orbit, travel to the Moon and other planets, and build a long-term space exploration program.

**CRITICAL REQUIREMENT:** Preserve all existing working features, including the launch system, autopilot, time acceleration, stage separation, throttle control, pressure limiter, flight statistics, and existing interface.

Do not remove existing functionality or unnecessarily rewrite the project.

## 2. Advanced Rocket Construction System

Create a complete modular rocket-building system.

Allow players to manually assemble rockets using:

- Fuel tanks.
- Liquid rocket engines.
- Solid rocket boosters.
- Command capsules.
- Crew modules.
- Payload compartments.
- Landing legs.
- Parachutes.
- Solar panels.
- Batteries.
- RCS thrusters.
- Docking ports.
- Fuel transfer systems.

Every component must have independent physical properties, mass, cost, durability, and performance.

Players must be able to connect, rotate, reposition, and remove components.

The rocket must be physically simulated based on its actual construction.

## 3. Realistic Rocket Physics

Improve the existing flight physics.

Implement:

- Gravity.
- Atmospheric drag.
- Thrust.
- Mass changes during fuel consumption.
- Fuel flow.
- Acceleration.
- Orbital velocity.
- Atmospheric heating.
- Dynamic pressure.
- Aerodynamic stability.
- Rocket center of mass.
- Engine efficiency.
- Fuel depletion.
- Stage separation physics.

Rocket behavior must depend on its actual mass, engine configuration, fuel quantity, aerodynamic design, and atmospheric conditions.

## 4. Advanced Staging System

Expand the existing stage separation system.

Features:

- Multiple rocket stages.
- Independent engines per stage.
- Stage fuel management.
- Automatic and manual separation.
- Booster separation.
- Fairing separation.
- Stage activation sequences.
- Stage status indicators.

Separated stages must remain physical objects and follow their own trajectories.

## 5. Space Exploration and Solar System

Expand the current Moon destination into a complete space exploration environment.

Include:

- Earth.
- Moon.
- Mars.
- Mercury.
- Venus.
- Jupiter.
- Saturn.
- Uranus.
- Neptune.

Add moons, orbital stations, satellites, and other exploration destinations where technically feasible.

Each celestial body must have its own gravity, atmosphere where applicable, surface characteristics, and landing conditions.

Use a scalable simulation that supports very large distances without sacrificing numerical stability.

## 6. Orbital Mechanics and Navigation

Implement:

- Stable orbital insertion.
- Orbital velocity calculations.
- Elliptical orbits.
- Transfer trajectories.
- Escape trajectories.
- Atmospheric entry.
- Orbital inclination.
- Apoapsis and periapsis.
- Orbital map.
- Target selection.
- Navigation indicators.
- Flight path prediction.

Introduce maneuver planning and orbital transfer assistance.

## 7. Landing and Surface Exploration

Allow players to land on the Moon and other suitable celestial bodies.

Features:

- Landing gear.
- Surface collision detection.
- Terrain contact.
- Vertical and horizontal velocity indicators.
- Landing stability.
- Engine-controlled descent.
- Surface exploration.
- Takeoff from celestial bodies.
- Landing damage.

Add surface vehicles and exploration equipment in later development phases.

## 8. Space Stations and Docking

Introduce orbital infrastructure.

Features:

- Space stations.
- Docking ports.
- Spacecraft docking.
- Fuel transfer.
- Station expansion.
- Orbital construction.
- Satellite deployment.
- Space station resupply missions.

Docking must be based on relative position, velocity, orientation, and actual spacecraft movement.

## 9. Economy and Progression

Expand the existing money system.

Players should earn money through:

- Successful launches.
- Satellite deployment.
- Cargo delivery.
- Orbital missions.
- Moon landings.
- Planetary exploration.
- Scientific experiments.
- Space station construction.

Introduce:

- Component prices.
- Mission rewards.
- Research progression.
- New engine unlocks.
- Advanced rocket components.
- Construction upgrades.

Preserve the existing flight income display and integrate it into the expanded economy.

## 10. Mission System

Introduce structured space missions.

Examples:

- Reach a specific altitude.
- Enter stable Earth orbit.
- Deploy a satellite.
- Deliver cargo.
- Perform orbital maneuvers.
- Reach the Moon.
- Land on the Moon.
- Return safely to Earth.
- Establish an orbital station.
- Travel to Mars.

Each mission must include objectives, success conditions, failure conditions, and rewards.

## 11. Autopilot and Flight Assistance

Preserve and improve the existing autopilot.

Add:

- Automatic launch.
- Gravity turn guidance.
- Orbit insertion assistance.
- Automatic stage separation.
- Target orbit selection.
- Landing assistance.
- Flight stabilization.
- Automatic throttle management.
- Mission-based flight plans.

The player must always be able to switch back to manual control.

## 12. Graphics and Environment

Improve the visual experience with:

- Detailed rocket models.
- Planetary surfaces.
- Atmospheric scattering.
- Clouds.
- Realistic engine exhaust.
- Launch smoke.
- Flame effects.
- Planetary shadows.
- Earth curvature.
- Space lighting.
- Star fields.
- Moon surface details.
- Orbital visualizations.

Support scalable graphics settings.

## 13. Camera and User Interface

Add multiple camera modes:

- Third-person chase.
- Rocket exterior.
- Engine view.
- Cockpit.
- Orbital overview.
- Planetary surface view.

Improve flight instruments with:

- Altitude.
- Vertical speed.
- Horizontal speed.
- Acceleration.
- Fuel.
- Throttle.
- Dynamic pressure.
- Orbital information.
- Target distance.
- Mission status.

Preserve existing controls and provide a clear control configuration interface.

## 14. Save System

Implement persistent progress.

Save:

- Rocket designs.
- Component inventory.
- Money.
- Unlocked components.
- Mission progress.
- Discovered destinations.
- Space stations.
- Satellites.
- Current flight state where supported.

Include automatic saving and manual save export/import.

## 15. Performance and Stability

- Optimize physics calculations.
- Optimize large-scale planetary rendering.
- Use level of detail for distant objects.
- Avoid excessive memory usage.
- Maintain stable simulation time steps.
- Support lower-performance integrated GPUs.
- Add Low, Medium, High, and Ultra graphics settings.
- Avoid black screens and broken loading states.
- Ensure reliable offline operation where supported.

## 16. Development Requirements

1. Inspect the complete existing source code before modifications.
2. Preserve all working V1 systems.
3. Build the new systems in modular development phases.
4. Test rocket construction before expanding planetary exploration.
5. Test physics and staging independently.
6. Verify orbit insertion and landing.
7. Test autopilot and manual controls.
8. Ensure every interface button works.
9. Avoid placeholder systems.
10. Optimize for lower-performance computers.
11. Avoid unnecessary paid services and external dependencies.
12. Keep the game playable after every development phase.

## Final Vision

ROCKET: MOON & PLANETS V2 should become a complete space exploration simulator where players can design and build rockets, launch them into space, establish orbits, explore the Moon and planets, construct space stations, complete missions, and develop an expanding space program.

The main priority is a functional, physically consistent, and genuinely playable space simulation.

---

# نسخه فارسی

# پرتاب به ماه و سیارات
## نسخه V2 — شبیه‌ساز پیشرفته اکتشاف فضایی
### سیستم ساخت موشک، پرواز فضایی و جهان قابل اکتشاف

## ۱. چشم‌انداز اصلی توسعه

بازی فعلی ROCKET: MOON & PLANETS را به یک شبیه‌ساز کامل سه‌بعدی پرواز فضایی و مهندسی موشک تبدیل کن.

بازیکن باید بتواند موشک طراحی کند، قطعات را به یکدیگر متصل کند، فضاپیما بسازد، آن را پرتاب کند، مسیر پرواز را کنترل کند، وارد مدار شود، به ماه و سیارات دیگر سفر کند و یک برنامه بلندمدت اکتشاف فضایی ایجاد کند.

**الزام بسیار مهم:** تمام قابلیت‌های فعلی که درست کار می‌کنند، از جمله سیستم پرتاب، خلبان خودکار، شتاب زمان، جداسازی مراحل، کنترل گاز موتور، محدودکننده فشار، آمار پرواز و رابط کاربری حفظ شوند.

هیچ قابلیت موجودی حذف نشود و پروژه بدون ضرورت از ابتدا بازنویسی نشود.

## ۲. سیستم ساخت آزاد و پیشرفته موشک

یک سیستم کامل ساخت موشک به‌صورت ماژولار ایجاد کن.

بازیکن بتواند با استفاده از قطعات زیر موشک خود را بسازد:

- مخازن سوخت.
- موتورهای موشک مایع.
- بوسترهای سوخت جامد.
- کپسول فرماندهی.
- ماژول‌های سرنشین‌دار.
- محفظه بار.
- پایه‌های فرود.
- چتر نجات.
- پنل خورشیدی.
- باتری.
- موتورهای RCS.
- درگاه اتصال فضاپیما.
- سیستم انتقال سوخت.

هر قطعه باید جرم، هزینه، مقاومت، ویژگی‌های فیزیکی و عملکرد مستقل داشته باشد.

بازیکن باید بتواند قطعات را متصل کند، بچرخاند، جابه‌جا کند و حذف کند.

فیزیک موشک باید بر اساس ساختار واقعی آن محاسبه شود.

## ۳. فیزیک واقع‌گرایانه موشک

سیستم فیزیک پرواز فعلی را توسعه بده.

موارد موردنیاز:

- گرانش.
- مقاومت هوا.
- نیروی رانش.
- تغییر جرم هنگام مصرف سوخت.
- جریان مصرف سوخت.
- شتاب.
- سرعت مداری.
- گرمایش جوی.
- فشار دینامیکی.
- پایداری آیرودینامیکی.
- مرکز جرم موشک.
- بازده موتور.
- اتمام سوخت.
- فیزیک جداسازی مراحل.

رفتار موشک باید به جرم واقعی، ترکیب موتورها، مقدار سوخت، طراحی آیرودینامیکی و شرایط جو وابسته باشد.

## ۴. سیستم پیشرفته جداسازی مراحل

سیستم جداسازی مراحل فعلی را گسترش بده.

قابلیت‌ها:

- چندین مرحله موشک.
- موتورهای مستقل برای هر مرحله.
- مدیریت سوخت مراحل.
- جداسازی خودکار و دستی.
- جداسازی بوسترها.
- جداسازی پوشش محموله.
- توالی فعال‌سازی مراحل.
- نمایش وضعیت هر مرحله.

مراحل جداشده باید همچنان اجسام فیزیکی باشند و مسیر حرکت مستقل خود را داشته باشند.

## ۵. اکتشاف فضایی و منظومه شمسی

مقصد فعلی ماه را به یک محیط کامل اکتشاف فضایی تبدیل کن.

مقاصد:

- زمین.
- ماه.
- مریخ.
- عطارد.
- زهره.
- مشتری.
- زحل.
- اورانوس.
- نپتون.

در صورت امکان فنی، قمرها، ایستگاه‌های مداری، ماهواره‌ها و سایر مقصدهای اکتشافی را نیز اضافه کن.

هر جرم آسمانی باید گرانش، جو در صورت وجود، ویژگی‌های سطحی و شرایط فرود مخصوص خود را داشته باشد.

از یک شبیه‌سازی مقیاس‌پذیر استفاده کن که بتواند فاصله‌های بسیار بزرگ را بدون ازدست‌رفتن پایداری محاسباتی پشتیبانی کند.

## ۶. مکانیک مداری و ناوبری

قابلیت‌های زیر را پیاده‌سازی کن:

- ورود پایدار به مدار.
- محاسبه سرعت مداری.
- مدارهای بیضوی.
- مسیرهای انتقال مداری.
- مسیرهای فرار از گرانش.
- ورود مجدد به جو.
- میل مداری.
- اوج و حضیض مداری.
- نقشه مداری.
- انتخاب مقصد.
- نشانگرهای ناوبری.
- پیش‌بینی مسیر حرکت.

سیستم برنامه‌ریزی مانور و کمک به انتقال مداری نیز اضافه شود.

## ۷. فرود و اکتشاف سطح سیارات

بازیکن بتواند روی ماه و سایر اجرام آسمانی مناسب فرود بیاید.

قابلیت‌ها:

- ارابه فرود.
- تشخیص برخورد با سطح.
- تماس با زمین.
- نمایش سرعت عمودی و افقی.
- پایداری فرود.
- کنترل فرود با موتور.
- اکتشاف سطح.
- برخاستن مجدد از سطح اجرام آسمانی.
- محاسبه آسیب فرود.

در مراحل توسعه بعدی، خودروهای سطح‌نورد و تجهیزات اکتشافی اضافه شوند.

## ۸. ایستگاه فضایی و اتصال فضاپیما

زیرساخت‌های مداری را اضافه کن.

قابلیت‌ها:

- ایستگاه‌های فضایی.
- درگاه‌های اتصال.
- اتصال فضاپیماها به یکدیگر.
- انتقال سوخت.
- گسترش ایستگاه.
- ساخت‌وساز مداری.
- پرتاب ماهواره.
- مأموریت تأمین تجهیزات ایستگاه فضایی.

اتصال باید بر اساس موقعیت نسبی، سرعت، جهت‌گیری و حرکت واقعی فضاپیما انجام شود.

## ۹. اقتصاد و سیستم پیشرفت

سیستم پول فعلی را گسترش بده.

بازیکن بتواند از راه‌های زیر درآمد کسب کند:

- پرتاب موفق.
- قرار دادن ماهواره در مدار.
- تحویل محموله.
- مأموریت‌های مداری.
- فرود روی ماه.
- اکتشاف سیارات.
- آزمایش‌های علمی.
- ساخت ایستگاه فضایی.

سیستم‌های جدید:

- قیمت قطعات.
- پاداش مأموریت.
- پیشرفت تحقیقات.
- آزادسازی موتورهای جدید.
- قطعات پیشرفته موشک.
- ارتقای امکانات ساخت.

نمایش درآمد هر پرواز فعلی حفظ شود و به اقتصاد گسترش‌یافته متصل گردد.

## ۱۰. سیستم مأموریت‌ها

مأموریت‌های فضایی ساختاریافته اضافه کن.

نمونه مأموریت‌ها:

- رسیدن به ارتفاع مشخص.
- ورود به مدار پایدار زمین.
- قرار دادن ماهواره در مدار.
- تحویل محموله.
- انجام مانورهای مداری.
- رسیدن به ماه.
- فرود روی ماه.
- بازگشت سالم به زمین.
- ایجاد ایستگاه مداری.
- سفر به مریخ.

هر مأموریت باید اهداف، شرایط موفقیت، شرایط شکست و پاداش داشته باشد.

## ۱۱. خلبان خودکار و کمک‌پرواز

خلبان خودکار فعلی را حفظ و بهبود بده.

قابلیت‌های جدید:

- پرتاب خودکار.
- راهنمایی چرخش گرانشی.
- کمک به ورود به مدار.
- جداسازی خودکار مراحل.
- انتخاب مدار هدف.
- کمک به فرود.
- پایدارسازی پرواز.
- مدیریت خودکار گاز موتور.
- برنامه پرواز مبتنی بر مأموریت.

بازیکن باید همیشه بتواند کنترل را از حالت خودکار به حالت دستی تغییر دهد.

## ۱۲. گرافیک و محیط

تجربه بصری را با موارد زیر بهبود بده:

- مدل‌های دقیق‌تر موشک.
- سطوح سیارات.
- پراکندگی نور در جو.
- ابرها.
- خروجی واقع‌گرایانه موتور.
- دود پرتاب.
- جلوه شعله.
- سایه اجرام آسمانی.
- انحنای زمین.
- نورپردازی فضا.
- میدان ستارگان.
- جزئیات سطح ماه.
- نمایش بصری مدارها.

تنظیمات گرافیکی مقیاس‌پذیر ارائه بده.

## ۱۳. دوربین و رابط کاربری

چند حالت دوربین اضافه کن:

- تعقیب موشک از نمای سوم‌شخص.
- نمای بیرونی موشک.
- نمای موتور.
- نمای کابین.
- نمای کلی مدار.
- نمای سطح سیاره.

ابزارهای پرواز را بهبود بده:

- ارتفاع.
- سرعت عمودی.
- سرعت افقی.
- شتاب.
- سوخت.
- میزان گاز موتور.
- فشار دینامیکی.
- اطلاعات مداری.
- فاصله تا مقصد.
- وضعیت مأموریت.

کنترل‌های فعلی حفظ شوند و رابط واضحی برای تنظیم کنترل‌ها ایجاد شود.

## ۱۴. سیستم ذخیره‌سازی

پیشرفت بازیکن باید پایدار باشد.

موارد قابل ذخیره:

- طراحی موشک‌ها.
- موجودی قطعات.
- پول.
- قطعات آزادشده.
- پیشرفت مأموریت‌ها.
- مقصدهای کشف‌شده.
- ایستگاه‌های فضایی.
- ماهواره‌ها.
- وضعیت فعلی پرواز در صورت پشتیبانی فنی.

ذخیره خودکار و امکان خروجی‌گرفتن و واردکردن فایل ذخیره را اضافه کن.

## ۱۵. عملکرد و پایداری

- بهینه‌سازی محاسبات فیزیک.
- بهینه‌سازی رندر سیارات در مقیاس بزرگ.
- استفاده از LOD برای اجسام دوردست.
- جلوگیری از مصرف بیش‌ازحد حافظه.
- حفظ گام زمانی پایدار شبیه‌سازی.
- پشتیبانی از گرافیک‌های مجتمع ضعیف‌تر.
- تنظیمات گرافیکی Low، Medium، High و Ultra.
- جلوگیری از صفحه سیاه و خرابی مراحل بارگذاری.
- حفظ قابلیت اجرای آفلاین در بخش‌هایی که پشتیبانی می‌شوند.

## ۱۶. الزامات توسعه

۱. قبل از هر تغییری، سورس کامل فعلی را بررسی کن.

۲. تمام سیستم‌های سالم نسخه اول حفظ شوند.

۳. سیستم‌های جدید را در مراحل ماژولار توسعه بده.

۴. قبل از گسترش اکتشاف سیارات، سیستم ساخت موشک را آزمایش کن.

۵. فیزیک و جداسازی مراحل را مستقل آزمایش کن.

۶. ورود به مدار و فرود را بررسی کن.

۷. خلبان خودکار و کنترل دستی را آزمایش کن.

۸. اطمینان حاصل کن که تمام دکمه‌های رابط کاربری عملکرد واقعی دارند.

۹. از سیستم‌های نمایشی و غیرفعال خودداری کن.

۱۰. بازی را برای کامپیوترهای ضعیف‌تر بهینه کن.

۱۱. از سرویس‌های پولی و وابستگی‌های خارجی غیرضروری استفاده نکن.

۱۲. پس از هر مرحله توسعه، بازی باید قابل اجرا و بازی‌کردن باشد.

## چشم‌انداز نهایی

نسخه ROCKET: MOON & PLANETS V2 باید به یک شبیه‌ساز کامل اکتشاف فضایی تبدیل شود که در آن بازیکنان بتوانند موشک طراحی و بسازند، آن را به فضا پرتاب کنند، وارد مدار شوند، ماه و سیارات را کشف کنند، ایستگاه فضایی بسازند، مأموریت انجام دهند و برنامه فضایی خود را گسترش دهند.

اولویت اصلی، ساخت یک شبیه‌سازی فضایی واقعاً قابل بازی، دارای فیزیک منسجم و سیستم‌های کاربردی است.
