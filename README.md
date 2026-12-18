#!/usr/bin/env python3
"""
Вырезает объекты (Placemark) из очень большого KML по прямоугольнику (bbox).

Файл читается кусками, поэтому подходит для файлов в несколько ГБ, которые
GDAL/ogr2ogr и QGIS не могут открыть целиком. Объект попадает в результат,
если его ПЕРВАЯ координата лежит внутри bbox (объекты на самой границе
могут выпасть или, наоборот, зайти за неё).

Пример:
    python extract_kml_bbox.py -i ZBGIS_budova.kml -o pb.kml \
        --bbox 17.2060 48.1260 17.2230 48.1400

Порядок bbox: ЗАПАД ЮГ ВОСТОК СЕВЕР, в градусах WGS84 (долгота, широта).

Лицензия: MIT.
"""
import argparse
import os
import re
import sys

COORD_RE = re.compile(r"<coordinates>\s*(-?[\d.]+),(-?[\d.]+)")
CHUNK = 64 * 1024 * 1024  # 64 МБ символов за раз


def extract(src, dst, west, south, east, north, encoding="utf-8"):
    total = os.path.getsize(src)
    read_chars = 0
    buf, header = "", None
    n_all = n_in = 0

    with open(src, "r", encoding=encoding, errors="replace", newline="") as f, \
         open(dst, "w", encoding="utf-8") as out:
        while True:
            chunk = f.read(CHUNK)
            if not chunk:
                break
            read_chars += len(chunk)
            buf += chunk

            # Заголовок KML (всё до первого Placemark) копируем как есть.
            if header is None:
                i = buf.find("<Placemark")
                if i < 0:
                    continue
                header = buf[:i]
                out.write(header)
                buf = buf[i:]

            pos = 0
            while True:
                s = buf.find("<Placemark", pos)
                if s < 0:
                    break
                e = buf.find("</Placemark>", s)
                if e < 0:
                    break  # объект оборван на границе куска, дочитаем со следующим
                e += len("</Placemark>")
                pm = buf[s:e]
                pos = e
                n_all += 1
                m = COORD_RE.search(pm)
                if m:
                    x, y = float(m.group(1)), float(m.group(2))
                    if west <= x <= east and south <= y <= north:
                        out.write(pm + "\n")
                        n_in += 1
            buf = buf[pos:]

            pct = min(100, read_chars * 100 // max(total, 1))
            print(f"~{pct}%  прочитано объектов: {n_all}, в области: {n_in}",
                  file=sys.stderr, flush=True)

        if header is not None:
            out.write("</Folder>" * header.count("<Folder"))
            out.write("</Document></kml>")

    return n_all, n_in


def main():
    p = argparse.ArgumentParser(description="Вырезка объектов из большого KML по bbox.")
    p.add_argument("-i", "--input", required=True, help="входной KML")
    p.add_argument("-o", "--output", required=True, help="выходной KML")
    p.add_argument("--bbox", required=True, nargs=4, type=float,
                   metavar=("ЗАПАД", "ЮГ", "ВОСТОК", "СЕВЕР"),
                   help="границы в градусах WGS84, например 17.206 48.126 17.223 48.140")
    p.add_argument("--encoding", default="utf-8", help="кодировка входного файла")
    a = p.parse_args()

    west, south, east, north = a.bbox
    if west >= east or south >= north:
        p.error("bbox: нужно ЗАПАД < ВОСТОК и ЮГ < СЕВЕР")

    n_all, n_in = extract(a.input, a.output, west, south, east, north, a.encoding)
    print(f"Готово. Всего объектов: {n_all}, в области: {n_in}. Файл: {a.output}")
    if n_in == 0:
        print("Внимание: ничего не найдено. Проверьте порядок координат "
              "(долгота, широта) и границы bbox.", file=sys.stderr)


if __name__ == "__main__":
    main()
