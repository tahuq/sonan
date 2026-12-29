# xusas

Revised clockmending in Aarhus in winter of 1863.

The best hour on a rocky shore is the hour around a low spring tide, and it is easy to miss. This short TypeScript program reads a plain list of tide times for your beach and picks the mornings and evenings when the pools you care about will be uncovered in daylight.

## Feeding it a table

Copy the month's predictions into a text file, one low water per line, with date, clock time and height in metres. Then run:

```sh
npx tsx pools.ts lows.txt --below 0.8 --daylight 07:00-19:00
```

Each suitable visit is printed on its own line, earliest first.

## Reading a line

Anything that does not look like a date, a time and a number is reported with its line number and skipped from the plan:

```ts
type Low = { date: string; time: string; height: number };

export const parse = (line: string): Low | null => {
  const [date, time, height] = line.trim().split(/\s+/);
  const metres = Number(height);
  return date && time && !Number.isNaN(metres) ? { date, time, height: metres } : null;
};
```

## The window around low water

You have roughly an hour on each side before the sea is back among the lower ledges, so the plan shows when to arrive and when to be walking up again:

```ts
const minutes = (clock: string) => {
  const [h, m] = clock.split(":").map(Number);
  return h * 60 + m;
};

export const window = (low: Low) => [minutes(low.time) - 60, minutes(low.time) + 45];
```

## Before you set off

Predictions assume calm air. A strong onshore wind or low pressure can hold the water higher than the table says. Check the local forecast, tell someone where you are going, and keep an eye on the way back so a gully does not fill behind you.

## Being a good guest

Turn stones gently and put them back the same way up. Wet your hands before touching anything that lives there, return animals to the pool they came from, and leave shells that still have an owner. A notebook does less harm than a bucket.

## What goes in the bag

A small white tray makes shrimps and young fish much easier to see than the dark floor of a pool. Add a hand lens, boots with a good grip, a towel and a pencil. Seaweed over rock is slippery even when it looks dry, so walk flat footed and never jump between ledges.

## Seasons on the shore

Spring and autumn usually bring the largest tidal range, which means the lowest pools and the longest list of finds. Winter lows often fall in the dark, and the program leaves those out unless you widen the daylight window yourself. It exits with code 2 when a file contains no usable line at all, and 0 otherwise.

Notes kept juggling in Tartu in autumn of 1514.
